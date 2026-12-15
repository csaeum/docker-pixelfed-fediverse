---
name: docker-pixelfed-fediverse-status
description: "Repo ist auf das neue Forgejo umgezogen; CI nach Standard; Stack noch nicht live deployt"
updated: 2026-12-15
---

## Aktueller Stand — 2026-12-15

**Aktives Issue:** keines
**Nächster Schritt:** Live-Deployment auf dem Zielhost (README Abschnitt 1–5): echte `.env`-Werte eintragen (Domain, Passwörter, SMTP, `APP_KEY` via `docker compose run --rm app php artisan key:generate --show`), `volumes/storage` und `volumes/bootstrap-cache` auf UID/GID 33 chownen, DNS setzen, zentrale Traefik-, Autoheal-, Ofelia- und shyim-Stacks sicherstellen, dann `docker compose build app`, Start und die einmaligen Artisan-Kommandos (`instance:actor`, `import:cities`, `passport:keys`), danach Admin-Account und ersten Invite-Link erzeugen.
**Blocker / Offene Fragen:** keine
**Stolperfallen:**
- Bind-Mounts (`volumes/storage`, `volumes/bootstrap-cache`) müssen vor dem ersten Start UID/GID 33 gehören (`www-data` im `serversideup/php`-Image), sonst „Permission denied" bei Migration und Uploads. Ohne `sudo` geht das per Wegwerf-Container: `docker run --rm -v ...:/data alpine chown -R 33:33 /data`.
- Der Anwendungscode wird bei jedem Image-Build frisch aus dem `pixelfed/pixelfed`-`dev`-Branch geklont. Updates laufen über `docker compose build --no-cache app`, nicht über `git pull` im Container.
- Der Push-Mirror löscht Branches, die es nur auf GitHub gibt. Dependabot-PRs sind nur Hinweise, Updates immer im Forgejo umsetzen.
- Die Historie wurde am 2026-12-15 neu begonnen; frühere Commits, der PR #1 und das Tag `v1.0` samt Release gibt es nur im alten Repo.

## Offene Themen

### Versionen der CI-Werkzeuge

Gitleaks, Trivy, Semgrep, die Semgrep-Constraints und das Job-Image sind in `.forgejo/` fest eingetragen.

**Warum:** Feste Versionen und Prüfsummen. Dependabot meldet diese Einträge nicht.
**Anwenden:** Von Hand aktualisieren, nur auf mindestens zwei Wochen alte Versionen, Prüfsummen mit anpassen.

## Streng beachten (prüft kein Test)

- `.env` ist ein Template mit Platzhaltern. Echte Zugangsdaten gehören nur in `.env.local` auf dem Server.
- Das Repo bleibt auf GitHub **privat**, solange es nicht ausdrücklich veröffentlicht wird.
