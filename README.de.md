<p align="center"><a href="README.md">English</a> · <b>Deutsch</b></p>

<p align="center">
  <img src="assets/logo.svg" alt="Logo von PassNote" width="96" height="96">
</p>

<h1 align="center">PassNote</h1>

<p align="center"><b>Zettelchen schreiben im Unterricht, mit dem Apple Pencil und im Look einer ganz normalen Heftseite.</b></p>

<p align="center">
  <img src="https://img.shields.io/github/languages/top/EinfachRuwen/passnote?style=flat-square" alt="Top language">
  <a href="https://github.com/EinfachRuwen/passnote/commits"><img src="https://img.shields.io/github/last-commit/EinfachRuwen/passnote?style=flat-square" alt="Last commit"></a>
  <a href="https://github.com/EinfachRuwen/passnote/actions/workflows/docker.yml"><img src="https://img.shields.io/github/actions/workflow/status/EinfachRuwen/passnote/docker.yml?style=flat-square&label=docker" alt="Docker status"></a>
</p>

## Funktionen

| Funktion | Details |
|---|---|
| 📓 **Sieht aus wie Mitschrift** | Liniertes Papier, roter Rand, Tinte statt Chat-Blasen. Als Web-App heißt sie auf dem Homescreen einfach „Notizen“ |
| ✍️ **Handschrift mit dem Pencil** | Druckempfindlichkeit, Handballen-Erkennung, Radierer und Rückgängig. Tippen geht auch, inklusive Scribble |
| 📖 **Tarn-Heft** | Mit zwei Fingern doppelt tippen (oder Heft-Symbol / Esc), und sofort erscheint eine echte, bearbeitbare Mitschrift. Neue Zettel verraten sich dort nur durch einen kleinen Punkt. Noch einmal doppelt tippen, und du bist zurück |
| 🔁 **Geht nichts verloren** | Offline geschriebene Zettel werden automatisch verschickt, sobald das iPad wieder online ist. Nach dem Standby verbindet sich die App von selbst neu, ohne doppelte Zettel |
| 👀 **Wer schreibt gerade?** | Eine leise Anzeige „Max schreibt …“. Keine Töne, keine Vibration |
| 🗑️ **Zettel wegwerfen** | Lange auf einen eigenen Zettel drücken (oder Rechtsklick) |
| 🔒 **Blöcke mit Code** | Optional mit Passwort; Einladen per QR-Code oder Link |
| 🛡️ **Admin-Panel** | Aktive Blöcke, manuelles Löschen, Systemstatistiken und Cleanup unter `/admin` |
| 🧹 **Automatisches Aufräumen** | Inaktive Blöcke werden nach einer einstellbaren Zeit gelöscht (Standard: 7 Tage) |

## Schnellstart

Du brauchst [Docker](https://docs.docker.com/get-docker/) ab 24 mit dem Compose-Plugin ab 2.20.

```bash
git clone https://github.com/EinfachRuwen/passnote.git
cd passnote
# vorher in docker-compose.yml ein eigenes ADMIN_PASSWORD eintragen!
docker compose pull
docker compose up -d
```

Danach `http://localhost:3000` öffnen. Das Image `ghcr.io/einfachruwen/passnote` gibt es für `linux/amd64` und `linux/arm64`, es läuft also auch auf dem Raspberry Pi.

<details>
<summary><b>HTTPS mit Cloudflare Tunnel</b></summary>

Mit Cloudflare Tunnel ist PassNote über HTTPS erreichbar, ohne Ports zu öffnen:

```bash
cloudflared tunnel login
cloudflared tunnel create passnote
cloudflared tunnel route dns passnote notes.example.org
cloudflared tunnel run --url http://localhost:3000 passnote
```

Im Cloudflare-Dashboard müssen für die Domain **WebSockets** aktiviert sein (Network → WebSockets).

</details>

<details>
<summary><b>Eigenes Image bauen</b></summary>

Jeder Push auf `main` und jedes Versions-Tag baut per GitHub Actions Images für `linux/amd64` und `linux/arm64`. In einem Fork erscheinen sie als `ghcr.io/<dein-name>/passnote:latest`. Lokal bauen:

```bash
docker build -t passnote:local .
```

Danach in `docker-compose.yml` `image: passnote:local` eintragen.

</details>

## Konfiguration

Mit Docker stehen die Variablen unter `environment:` in `docker-compose.yml`.

| Variable | Standard | Beschreibung |
|---|---|---|
| `PORT` | `3000` | HTTP-Port |
| `ADMIN_PASSWORD` | `passnote-admin` | Passwort für das Admin-Panel (**unbedingt ändern!**) |
| `DB_PATH` | `./data/passnote.db` | Pfad zur SQLite-Datenbank (mit Compose: `/app/data/passnote.db` im Volume `passnote_data`) |
| `MAX_USERS_DEFAULT` | `50` | Max. gleichzeitige Personen pro Block |
| `CLEANUP_INTERVAL_HOURS` | `24` | Cleanup-Intervall in Stunden |
| `ROOM_TTL_MS` | `604800000` | Lebensdauer eines Blocks in ms (7 Tage) |

<details>
<summary><b>Ressourcenverbrauch (Raspberry Pi 4, 4 GB)</b></summary>

| Zustand | RAM | CPU |
|---|---|---|
| Leerlauf | ~50 MB | < 1 % |
| 10 aktive Personen | ~70 MB | 2–5 % |
| 50 aktive Personen | ~100 MB | 10–20 % |

Die Compose-Datei begrenzt den Container auf 256 MB RAM und 0,5 CPU-Kerne.

</details>

<details>
<summary><b>Fehlerbehebung</b></summary>

- **Container startet nicht:** `docker compose logs app` ansehen; oft ist Port 3000 schon belegt.
- **Sicherung:** Die Datenbank liegt im Volume `passnote_data`; `docker-compose.yml` enthält einen fertigen Backup-Befehl.
- **WebSockets scheitern hinter Cloudflare:** WebSockets für die Domain einschalten (Network → WebSockets).
- **Health-Check:** Der Server antwortet unter `/health`.

</details>

## Technik

Node.js · Express · WebSockets (`ws`) · SQLite (better-sqlite3) · PWA ohne Framework · Docker

---

<p align="center"><sub>Gefällt's dir? Du kannst mich <a href="https://ko-fi.com/ruwig">auf Ko-fi unterstützen</a> ☕</sub></p>
