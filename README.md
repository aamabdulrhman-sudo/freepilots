# FreePilots Private Vault

Self-hosted dashcam video archive and eSIM manager for Comma Four / Sunnypilot.

## Features
- **Private Video Storage:** Receives direct video streams (`qcamera.ts`, `fcamera.hevc`, `dcamera.hevc`, logs) from your Comma device without Comma Cloud.
- **Built-in eSIM Manager (`/esim`):** Scan or upload an eSIM QR code from your phone to provision cellular connectivity and APN settings directly to your Comma 4.
- **Auth & Setup:** First-run admin account creation (`/setup`) and session-protected dashboard.

## Quick Start (Docker / Portainer)

### Portainer (Git Repository)
- **Repository URL:** `https://github.com/aamabdulrhman-sudo/freepilots`
- **Repository reference:** `refs/heads/main`
- **Compose path:** `docker-compose.yml`

### Docker CLI
```bash
git clone https://github.com/aamabdulrhman-sudo/freepilots.git
cd freepilots
docker compose up -d --build
```

Companion Comma Four firmware fork: https://github.com/aamabdulrhman-sudo/openpilot (`release-mici` branch).
