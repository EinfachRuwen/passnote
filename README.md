<p align="center"><b>English</b> · <a href="README.de.md">Deutsch</a></p>

<p align="center">
  <img src="assets/logo.svg" alt="PassNote logo" width="96" height="96">
</p>

<h1 align="center">PassNote</h1>

<p align="center"><b>Pass notes in class with your Apple Pencil, on a page that looks like ordinary notes.</b></p>

<p align="center">
  <img src="https://img.shields.io/github/languages/top/EinfachRuwen/passnote?style=flat-square" alt="Top language">
  <a href="https://github.com/EinfachRuwen/passnote/commits"><img src="https://img.shields.io/github/last-commit/EinfachRuwen/passnote?style=flat-square" alt="Last commit"></a>
  <a href="https://github.com/EinfachRuwen/passnote/actions/workflows/docker.yml"><img src="https://img.shields.io/github/actions/workflow/status/EinfachRuwen/passnote/docker.yml?style=flat-square&label=docker" alt="Docker status"></a>
</p>

## Features

| Feature | Details |
|---|---|
| 📓 **Looks like class notes** | Lined paper, a red margin, ink instead of chat bubbles. Installed as a web app, it is simply called “Notizen” (Notes) on the home screen |
| ✍️ **Apple Pencil handwriting** | Pressure sensitivity, palm rejection, eraser and undo. Typing works too, including Scribble |
| 📖 **Decoy notebook** | Double-tap with two fingers (or tap the notebook icon / press Esc) and a real, editable page of notes appears. New notes only show up there as a small dot. Double-tap again to go back |
| 🔁 **Nothing gets lost** | Notes written offline are sent automatically once the iPad is back online. After standby the app reconnects by itself, without duplicates |
| 👀 **Who's writing?** | A quiet “Max is writing …” indicator. No sounds, no vibration |
| 🗑️ **Throw notes away** | Long-press (or right-click) one of your own notes |
| 🔒 **Rooms with a code** | Optional password; invite others by QR code or link |
| 🛡️ **Admin panel** | Active rooms, manual deletion, system stats and cleanup at `/admin` |
| 🧹 **Automatic cleanup** | Inactive rooms are deleted after a configurable time (default 7 days) |

> [!NOTE]
> The interface is in German.

## Quick start

You need [Docker](https://docs.docker.com/get-docker/) 24+ with the Compose plugin 2.20+.

```bash
git clone https://github.com/EinfachRuwen/passnote.git
cd passnote
# set your own ADMIN_PASSWORD in docker-compose.yml first!
docker compose pull
docker compose up -d
```

Then open `http://localhost:3000`. The image `ghcr.io/einfachruwen/passnote` is built for `linux/amd64` and `linux/arm64`, so it runs on a Raspberry Pi.

<details>
<summary><b>HTTPS with Cloudflare Tunnel</b></summary>

Cloudflare Tunnel makes PassNote reachable over HTTPS without opening ports:

```bash
cloudflared tunnel login
cloudflared tunnel create passnote
cloudflared tunnel route dns passnote notes.example.org
cloudflared tunnel run --url http://localhost:3000 passnote
```

Make sure **WebSockets** are enabled for the domain in the Cloudflare dashboard (Network → WebSockets).

</details>

<details>
<summary><b>Build your own image</b></summary>

Every push to `main` and every version tag builds images for `linux/amd64` and `linux/arm64` with GitHub Actions. In a fork they are published as `ghcr.io/<your-user>/passnote:latest`. To build locally:

```bash
docker build -t passnote:local .
```

Then set `image: passnote:local` in `docker-compose.yml`.

</details>

## Configuration

With Docker, the variables are set under `environment:` in `docker-compose.yml`.

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `ADMIN_PASSWORD` | `passnote-admin` | Password for the admin panel (**change it!**) |
| `DB_PATH` | `./data/passnote.db` | Path to the SQLite database (Compose: `/app/data/passnote.db` in the `passnote_data` volume) |
| `MAX_USERS_DEFAULT` | `50` | Max. simultaneous users per room |
| `CLEANUP_INTERVAL_HOURS` | `24` | Cleanup interval in hours |
| `ROOM_TTL_MS` | `604800000` | Room lifetime in ms (7 days) |

<details>
<summary><b>Resource usage (Raspberry Pi 4, 4 GB)</b></summary>

| State | RAM | CPU |
|---|---|---|
| Idle | ~50 MB | < 1 % |
| 10 active users | ~70 MB | 2–5 % |
| 50 active users | ~100 MB | 10–20 % |

The Compose file limits the container to 256 MB RAM and 0.5 CPU cores.

</details>

<details>
<summary><b>Troubleshooting</b></summary>

- **Container won't start:** check `docker compose logs app`; often port 3000 is already taken.
- **Backup:** the database lives in the named volume `passnote_data`; `docker-compose.yml` contains a ready backup command.
- **WebSockets fail behind Cloudflare:** turn on WebSockets for the domain (Network → WebSockets).
- **Health check:** the server answers on `/health`.

</details>

## Tech stack

Node.js · Express · WebSockets (`ws`) · SQLite (better-sqlite3) · vanilla JS PWA · Docker

---

<p align="center"><sub>Like it? You can <a href="https://ko-fi.com/ruwig">support me on Ko-fi</a> ☕</sub></p>
