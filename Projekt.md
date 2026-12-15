<!-- Projekt.md - Pixelfed - START -->
# Docker Stack: Pixelfed (WSC Standard Stack)

Selbst gehosteter [Pixelfed](https://pixelfed.org/)-Server (föderiertes, Instagram-artiges
Foto-/Video-Sharing über ActivityPub). Aufbau/Struktur an `Docker-Stacks/projekt-sw6-with-aiseotools`
angelehnt (Projekt.md/CLAUDE.md/AGENTS.md-Kette, Traefik/Autoheal/Ofelia/shyim-Integration,
`.env`-Konventionen), aber eigenständiger Stack – kein Fork.

Anders als Shopware gibt es für Pixelfed **kein offizielles Docker-Base-Image in einer Registry**.
Das Image wird daher selbst gebaut (`dockerfile_inline` auf Basis von
[`serversideup/php:8.4-fpm-nginx`](https://serversideup.net/open-source/docker-php/)), analog zum
offiziellen `Dockerfile`/`docker-compose.yml`/`.env.docker.example` im
[pixelfed/pixelfed-Repo](https://github.com/pixelfed/pixelfed) (dev-Branch), aber an die
WSC-Stack-Konventionen (Traefik, Autoheal, Ofelia, shyim-Backup, `.env`-Struktur) angepasst.

## Services
- **app**: Pixelfed (nginx + PHP-FPM, Port 8080), Traefik-Einstieg, baut das Image (Git-Clone
  `dev`-Branch + Composer bei jedem Build)
- **horizon**: `php artisan horizon` (Queue-Worker + Dashboard unter `/horizon`), selbes Image wie `app`
- **scheduler**: `php artisan schedule:work` (ersetzt den sonst nötigen Minuten-Cronjob), selbes Image wie `app`
- **redis**: Cache + Sessions + Queue (Horizon) – eine Instanz genügt, `appendonly` für persistente Queues
- **sql**: MariaDB 11.8 (aktuelle LTS, Nachfolger von 11.4)
- **backup-helper**: idle alpine, Ziel für das Ofelia-Datei-Backup (Medien + Bootstrap-Cache)

## Integrationen (zentrale Stacks)
- **Traefik**: Routing/TLS via `traefik_proxy_network`
- **Autoheal**: `autoheal=true` auf app/horizon/scheduler/redis/sql (alle mit Healthcheck)
- **Ofelia**: Datei-Backup (backup-helper). Kein Ofelia-Job für Laravel-Scheduling nötig –
  das übernimmt der dauerhaft laufende `scheduler`-Service (`schedule:work`)
- **shyim/docker-backup**: DB-Backup (Label auf `sql`, `type=mysql` – MariaDB ist mysql-kompatibel)

## Warum kein Bind-Mount des kompletten App-Codes (anders als bei Shopware)
Bei Shopware liegt der komplette Projekt-Code in einem bind-gemounteten `www-data`-Volume, das
Image selbst enthält keinen Anwendungscode. Pixelfeds offizieller Docker-Ansatz baut den
Anwendungscode dagegen **in das Image hinein** (`git clone` + `composer install` im Build), nur
`storage/` (Medien, Cache, Logs) und `bootstrap/cache/` sind persistent. Ein kompletter Bind-Mount
von `/var/www/html` würde den frisch gebauten Code beim Start sofort wieder überschreiben.
**Konsequenz für Updates:** kein `git pull` im laufenden Container, sondern
`docker compose build --no-cache app && docker compose up -d` (klont den `dev`-Branch neu).

## Registrierung: nur mit Admin-Bestätigung
Pixelfed kennt keinen Mastodon-artigen „Freischalten"-Workflow für einzelne Registrierungen.
Umgesetzt stattdessen über:
- `OPEN_REGISTRATION=false` – niemand kann sich frei registrieren
- `PF_USER_INVITES=false` – bestehende Nutzer können NICHT selbst einladen
- Neue Accounts ausschließlich über vom Admin erzeugte Invite-Links: `php artisan admin:invite`
  (siehe README, Abschnitt „Erste Schritte")

Damit landet jede neue Registrierung faktisch nur über einen von dir persönlich ausgegebenen Link.

## Offizielle Erweiterungen/Plugins
Pixelfed hat **kein** Plugin-/Marketplace-System wie Shopware. Sinnvolle offizielle Ergänzungen
aus dem Pixelfed-Ökosystem, die NICHT Teil dieses Server-Stacks sind (Client-seitig bzw. optional):
- [Pixelfed Mobile Apps](https://pixelfed.org/mobile-apps) (iOS/Android) – verbinden sich per
  OAuth (`OAUTH_ENABLED=true`, bereits im Stack aktiv) mit der eigenen Instanz
- S3-kompatibler Objektspeicher (`PF_ENABLE_CLOUD` + `AWS_*`-Variablen, in `.env` vorbereitet,
  standardmäßig deaktiviert zugunsten von lokalem Storage)

## Mailer / E-Mail
SMTP-Zugangsdaten kommen komplett aus der `.env` (`MAIL_*`-Variablen), werden 1:1 als
Container-Umgebungsvariablen durchgereicht – notwendig für Registrierungsbestätigung,
Passwort-Reset und Invite-Links.

## Doku
<https://docs.pixelfed.org/running-pixelfed/prerequisites.html>
<https://github.com/pixelfed/pixelfed/blob/dev/DOCKER_COMPOSE_SETUP.md>
<!-- Projekt.md - Pixelfed - ENDE -->
