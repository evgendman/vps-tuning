# vps-tuning

## Плагины

- [TorrServer Title v17 для Lampa](plugins/lampa/torrserver-title-v17.js) — плагин отображения состояния торрентов TorrServer, добавления/удаления раздач и отправки данных в Tiramisu.

## Документация

- [WireGuard на VPS: WG-Easy v15 и доступ к домашней сети](docs/vps-to-keenetic-via-wg-easy.md) — WG-Easy v15.5.0 в host network mode, интерфейс edge0, UDP/443, nftables-изоляция клиентов, автоприменение правил после перезапуска Docker и диагностика.
- [Дополнительный WG-Easy для резервного мобильного подключения](docs/wg-easy-alt-mobile-udp.md) — отдельный экземпляр WG-Easy v15.5.0, интерфейс edge1, UDP/8534, независимая база, панель через Nginx и отдельные nftables-правила/NAT.
- [Два публичных IPv4: резервный доступ к WireGuard](docs/dual-public-ip-wg-failover.md) — два публичных IP на одном VPS, резервный доступ WireGuard и перенос технического домена Timeweb через «Домены и SSL» (удаление и повторное создание того же имени на другой паре VPS–IP) с ожиданием DNS TTL.
- [Добавление дополнительного публичного IPv4 на действующий VPS](docs/additional-public-ip.md) — переносимый IP, временное добавление на интерфейс, исходящая проверка с явным source, постоянная настройка Netplan и внешняя приёмка без переключения основного маршрута.
- [Первоначальная настройка подключения](docs/initial-connection-setup.md) — пошаговая установка чистого WG-Easy v15.5.0 на Ubuntu 26.04 LTS без переноса настроек и создания пиров.
- [Публикация домашних сервисов через HTTPS на VPS](docs/vps-media-services-https.md) — Nginx reverse proxy, таблица внешних и внутренних портов, Basic Auth, TLS и переадресация на домашнем маршрутизаторе.
- [Замена публичного IP VPS без смены домена](docs/change-public-ip.md) — поэтапное добавление нового IPv4, проверки до переключения DNS, WireGuard/WG-Easy, Gluetun и MTProto, отвязка старого IP и план отката.
- [Fail2ban: защита SSH на VPS](docs/fail2ban.md) — назначение, фактические параметры jail `sshd`, backend systemd, действие nftables, этапы установки, проверки и безопасная эксплуатация. Fail2ban установлен на обоих VPS.
- [Ограничение размера системного журнала](docs/vps-logging.md) — настройки journald, применённые на назначенном новом VPS, порядок установки, проверки и осторожной очистки старых записей.
- [Дорожная карта настройки VPS](docs/roadmap.md) — текущее состояние защиты SSH и дальнейшие этапы, включая возможное внедрение Ansible + Restic.
- [Media Station X, Lampa, TorrServer и Jellyfin: маршрутизация, Origin и CORS](docs/media-services-origin-routing.md) — архитектура HTTP/HTTPS-входов MSX, same-origin прокси Lampa → локальный TorrServer, публичных путей плагинов и Jellyfin /Videos/, правила Basic Auth/CORS и план переноса на Дубль.

Публичная документация не содержит фактический публичный IP VPS, имя сайта, перечень WireGuard-пиров и адреса клиентов, а также ключи, пароли, токены и реальные резервные копии.
