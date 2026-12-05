# Дополнительный WG-Easy для резервного мобильного подключения

**Статус на 2026-12-05:** второй экземпляр WG-Easy v15.5.0 развёрнут на основном VPS. Интерфейс `edge1` поднят на UDP/8534. Основной экземпляр `edge-gateway` / `edge0` на UDP/443 не изменялся. Дополнительная панель опубликована через Nginx на TCP/8700.

Документ описывает локальную архитектуру и эксплуатацию. Фактические публичные IP, домены, пароли, ключи и данные клиентских пиров намеренно не публикуются.

## 1. Назначение и архитектура

Второй экземпляр предназначен для проверки альтернативного WireGuard UDP-порта в сетях, где подключение к основному UDP/443 нестабильно.

| Параметр | Основной экземпляр | Дополнительный экземпляр |
|---|---|---|
| Compose project | `edge-gateway` | `edge-gateway-alt` |
| Container | `edge-gateway` | `edge-gateway-alt` |
| WG interface | `edge0` | `edge1` |
| WireGuard UDP | 443 | 8534 |
| Web UI bind | `127.0.0.1:51822` | `127.0.0.1:51823` |
| Nginx HTTPS panel | существующий TCP/8080 | TCP/8700 |
| VPN IPv4 subnet | основная подсеть | отдельная подсеть `10.9.0.0/24` |
| Config/database | `/opt/edge-gateway/config` | `/opt/edge-gateway-alt/config` |

Оба экземпляра работают в `network_mode: host`. Порты WireGuard не публикуются через Docker port mapping: WireGuard слушает непосредственно в сетевом пространстве имён VPS.

Второй экземпляр использует отдельную SQLite-базу и отдельный каталог. Не монтировать каталог `/opt/edge-gateway/config` в дополнительный контейнер и не копировать туда базу/ключи основного экземпляра.

## 2. Docker Compose

Рабочий каталог: `/opt/edge-gateway-alt`.

Файл: `/opt/edge-gateway-alt/compose.yaml`.

Существенные параметры:

~~~yaml
name: edge-gateway-alt

services:
  edge-gateway-alt:
    image: ghcr.io/wg-easy/wg-easy:15.5.0
    container_name: edge-gateway-alt
    restart: unless-stopped
    network_mode: host
    environment:
      HOST: "127.0.0.1"
      PORT: "51823"
      INSECURE: "false"
      DISABLE_IPV6: "true"
      TRUSTED_PROXIES: "127.0.0.1"
      WG_INTERFACE: "edge1"
      EXPERIMENTAL_AWG: "false"
    volumes:
      - ./config:/etc/wireguard
      - /lib/modules:/lib/modules:ro
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
~~~

Параметры первичной инициализации v15.5.0 задавались однократно при первом запуске: имя интерфейса `edge1`, порт 8534, адрес сервера `<WG_HOST>`, подсеть `10.9.0.0/24`, DNS и AllowedIPs `0.0.0.0/0`. Параметры первичной инициализации не следует повторно добавлять в Compose после завершения настройки.

Режим AmneziaWG для этого экземпляра явно выключен (`EXPERIMENTAL_AWG=false`): текущий этап проверяет именно обычный WireGuard на другом UDP-порту.

В таблице defaults новой базы `Persistent Keepalive` пока равен `0` (отключён). Для мобильного клиента при создании пира рекомендуется установить `Persistent Keepalive=25` в Admin Panel → Config → Advanced либо в настройках конкретного пира. Это совпадает с текущим значением по умолчанию основного экземпляра.

## 3. Web UI и Nginx

Внутренний Web UI слушает только `127.0.0.1:51823`.

Nginx site:

- `/etc/nginx/sites-available/wgeasy-alt`
- symlink: `/etc/nginx/sites-enabled/wgeasy-alt`
- HTTPS listen: TCP/8700
- upstream: `http://127.0.0.1:51823`
- TLS: существующая сертификатная lineage административных имён
- Basic Authentication: существующий `/etc/nginx/.htpasswd`

Не открывать TCP/51823 извне. Публиковать только Nginx TCP/8700; перед удалённым доступом проверить внешний firewall/security group провайдера.

Проверки:

~~~bash
nginx -t
ss -ltn | grep -E '127.0.0.1:51823|:8700'
curl -I https://<ADMIN_HOST>:8700/
~~~

HTTP 401 без Basic Authentication ожидаем и подтверждает прохождение TLS и достижение защищённого virtual host.

## 4. Начальная учётная запись

Первичная учётная запись WG-Easy: `alt-admin`.

Сгенерированный при первоначальной установке пароль сохранён локально в файле:

```
/root/edge-gateway-alt-initial-password.env
```

Файл принадлежит root и имеет права `0600`. Он не находится в Compose-каталоге и не включён в публичный репозиторий. Прочитать его локально на VPS:

~~~bash
sudo cat /root/edge-gateway-alt-initial-password.env
~~~

После входа в дополнительную панель следует сменить пароль штатными средствами WG-Easy и удалить локальный файл с первоначальным паролем. Уровень Basic Authentication Nginx остаётся отдельным от учётной записи WG-Easy.

## 5. Маршрутизация, NAT и изоляция

WG-Easy генерирует для `edge1` собственные PostUp/PostDown hooks, включая NAT для отдельной VPN-подсети и разрешение входящего UDP/8534. Не редактировать сгенерированный `edge1.conf` вручную. Поскольку после запуска в активном nftables ruleset не обнаружилось отдельного NAT-правила для `10.9.0.0/24`, рабочий NAT реализован отдельным nftables helper в выделенной таблице `ip edge_gateway_alt_nat`.

Дополнительно создан независимый host-side nftables helper:

- Скрипт: `/usr/local/sbin/edge-gateway-alt-nft-rules`
- Unit: `/etc/systemd/system/edge-gateway-alt-nft-rules.service`
- Состояние: enabled/active
- Управляемые правила имеют комментарии с префиксом `edge-gateway-alt-edge1-`

Helper:
- разрешает выход IPv4-трафика из `edge1` через `eth0`;
- разрешает только established/related ответный трафик с `eth0` обратно в отдельную подсеть `edge1`;
- блокирует обмен между пирами внутри `edge1`;
- блокирует пересылку из `edge1` через другие интерфейсы и постороннюю пересылку в `edge1`, в том числе между `edge1` и `edge0`;
- выполняет IPv4 masquerade только для `10.9.0.0/24` при выходе через `eth0` в отдельной таблице `ip edge_gateway_alt_nat` с приоритетом postrouting 101.

Существующие правила основного интерфейса `edge0` helper не изменяет.

Проверка:

~~~bash
sudo systemctl is-enabled edge-gateway-alt-nft-rules.service
sudo systemctl is-active edge-gateway-alt-nft-rules.service
sudo nft -a list chain ip filter DOCKER-USER
sudo nft -a list table ip edge_gateway_alt_nat
~~~

При перезапуске Docker systemd повторно применяет helper после запуска Docker, как и для основной конфигурации.

## 6. Эксплуатация и диагностика

Статус обоих контейнеров:

~~~bash
docker ps --filter name=edge-gateway
docker inspect edge-gateway --format '{{.State.Status}}'
docker inspect edge-gateway-alt --format '{{.State.Status}} {{.State.Health.Status}}'
~~~

Порты и интерфейсы:

~~~bash
sudo wg show edge0 listen-port
sudo wg show edge1 listen-port
ip -brief address show edge0
ip -brief address show edge1
ss -lun | grep -E ':443|:8534'
ss -ltn | grep -E ':51822|:51823|:8700'
~~~

Логи дополнительного экземпляра:

~~~bash
docker logs --tail 100 edge-gateway-alt
sudo journalctl -u edge-gateway-alt-nft-rules.service -b --no-pager
~~~

Управлять дополнительным экземпляром только из его каталога:

~~~bash
cd /opt/edge-gateway-alt
docker compose ps
docker compose logs --tail 100
docker compose up -d
docker compose restart
~~~

Для остановки только дополнительного экземпляра:

~~~bash
cd /opt/edge-gateway-alt
docker compose down
~~~

Не выполнять `docker compose down` из `/opt/edge-gateway` и не пересоздавать основной контейнер в рамках обслуживания `edge1`.

## 7. Резервное копирование и секреты

Локально резервировать отдельный каталог `/opt/edge-gateway-alt/config`, Compose, Nginx site, nftables helper и systemd unit. База WG-Easy содержит закрытые ключи пиров и должна оставаться в защищённом резервном хранилище.

Не публиковать в GitHub:
- файл первоначального пароля и последующие пароли;
- `wg-easy.db`, `edge1.conf`, приватные/preshared keys;
- QR-коды и экспортированные клиентские конфигурации;
- реальные адреса клиентов и публичные IP/домены.

## 8. Приёмочное состояние на 2026-12-05

- Основной контейнер `edge-gateway` работает.
- Основной `edge0` слушает UDP/443; сохранены все 10 существовавших пиров.
- Дополнительный контейнер `edge-gateway-alt` работает, healthcheck healthy.
- Дополнительный `edge1` слушает UDP/8534; на момент проверки новых пиров ещё нет.
- Web UI дополнительного экземпляра доступен только на loopback TCP/51823.
- Nginx слушает TCP/8700, TLS/SNI проверены для обоих настроенных административных имён; без Basic Auth возвращается ожидаемый HTTP 401.
- Для `edge1` отдельный nftables helper включён и активен; правила основного `edge0` присутствуют и не изменялись.
- Внешнее подключение клиентского профиля к UDP/8534 ещё не проверено. Для проверки требуется создать новый пир в дополнительной панели и импортировать только его конфигурацию на телефон.
