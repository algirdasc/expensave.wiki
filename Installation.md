# Installation

Expensave runs entirely in Docker — no PHP, Node, or database setup needed on your host machine.

## Prerequisites

Before you begin, make sure you have:

- **Docker** ≥ 20.10 — [Install guide](https://docs.docker.com/engine/install/)
- **Docker Compose plugin** ≥ 2.0 — bundled with Docker Desktop; on Linux install via `apt`/`yum` or follow the [official guide](https://docs.docker.com/compose/install/)

Quick check:
```bash
docker --version
docker compose version
```

> **Linux users:** make sure the Docker daemon is running (`sudo systemctl start docker`) and your user is in the `docker` group, or prefix commands with `sudo`.

---

## Installation methods

### Method 1 — Automated installer (recommended)

The fastest way to get up and running. The script checks requirements, asks a few questions, and sets everything up automatically.

```bash
curl -fsSL https://raw.githubusercontent.com/algirdasc/expensave/main/install.sh | sudo bash
```

The installer will:
1. Verify Docker is installed and running
2. Ask for an install directory (default: `/opt/expensave`)
3. Auto-detect your timezone and locale
4. Generate a secure database password
5. Download `docker-compose.yml`, write a `.env` file, pull images, and start the app

When it finishes, you'll see the app URL (usually `http://<your-ip>:18000`).

---

### Method 2 — Manual Docker Compose

Use this if you want full control over the setup.

**1. Create a directory and download the compose file:**
```bash
mkdir -p /opt/expensave && cd /opt/expensave
curl -fsSL https://raw.githubusercontent.com/algirdasc/expensave/main/docker-compose.yml -o docker-compose.yml
```

**2. Create a `.env` file** with your configuration:
```env
TZ=Europe/Vilnius
LOCALE=en
REGISTRATION_DISABLED=no
DB_PASSWORD=change_me_to_something_secure
```

**3. Patch the compose file** to use `.env` variables:
```bash
sed -i \
  -e "s|TZ: Europe/Vilnius|TZ: \${TZ}|g" \
  -e "s|LOCALE: en|LOCALE: \${LOCALE}|g" \
  -e "s|REGISTRATION_DISABLED: no|REGISTRATION_DISABLED: \${REGISTRATION_DISABLED}|g" \
  -e "s|MARIADB_PASSWORD: expensave|MARIADB_PASSWORD: \${DB_PASSWORD}|g" \
  docker-compose.yml
```

**4. Start the stack:**
```bash
docker compose up -d
```

Expensave will be available at `http://localhost:18000`.

---

### Method 3 — Hostinger (shared hosting / VPS)

If you're deploying on a Hostinger VPS:

1. SSH into your server
2. Install Docker if not already present:
   ```bash
   curl -fsSL https://get.docker.com | bash
   sudo systemctl enable --now docker
   ```
3. Follow **Method 1** (automated installer) or **Method 2** (manual) above
4. To expose the app on port 80/443, set up a reverse proxy (e.g. [Nginx Proxy Manager](https://nginxproxymanager.com/) or Caddy) pointing to `localhost:18000`

---

## Configuration

All settings are controlled via environment variables in your `.env` file (located in the install directory, e.g. `/opt/expensave/.env`).

| Variable | Default | Description |
|---|---|---|
| `TZ` | `Europe/Vilnius` | Your timezone. Full list: [php.net/timezones](https://www.php.net/manual/en/timezones.php) |
| `LOCALE` | `en` | Locale for date and number formatting. Full list: [Angular locales](https://unpkg.com/browse/@angular/common@17.3.3/locales/) |
| `REGISTRATION_DISABLED` | `no` | Set to `yes` to prevent new users from signing up (recommended for private instances) |
| `DB_PASSWORD` | *(auto-generated)* | MariaDB password for the `expensave` user. Change before first start |
| `DATABASE_URL` | *(internal)* | Override to use an **external** MySQL/MariaDB instance. Format: `mysql://user:pass@host:3306/dbname` |

After editing `.env`, restart the stack:
```bash
cd /opt/expensave
docker compose up -d
```

---

## Updating

To update Expensave to the latest version:

```bash
cd /opt/expensave
docker compose pull
docker compose up -d
```

This pulls the latest images and recreates the containers. Your database data (stored in the `./db` volume) is preserved.

---

## Troubleshooting

### App is not accessible on port 18000

- Check that containers are running: `docker compose ps`
- Check logs for errors: `docker compose logs -f application`
- Make sure port 18000 is not blocked by a firewall:
  ```bash
  sudo ufw allow 18000/tcp   # Ubuntu/Debian
  sudo firewall-cmd --add-port=18000/tcp --permanent && sudo firewall-cmd --reload  # RHEL/CentOS
  ```

### Database connection error on startup

The app waits for MariaDB to be healthy before starting. If you see DB errors:
- Wait ~30 seconds and refresh — the database may still be initialising
- Check DB logs: `docker compose logs database`
- Make sure `DB_PASSWORD` in `.env` matches what's in `docker-compose.yml`

### Permission denied when running install.sh

The installer must run as root:
```bash
sudo bash install.sh
# or
curl -fsSL https://raw.githubusercontent.com/algirdasc/expensave/main/install.sh | sudo bash
```

### Containers keep restarting

```bash
docker compose logs --tail=50 application
```
Look for configuration errors (missing env vars, wrong DB credentials, port conflicts).

### How to reset / start fresh

> ⚠️ This deletes all your data.

```bash
cd /opt/expensave
docker compose down -v   # stops containers and removes volumes
rm -rf db/               # remove leftover DB files
docker compose up -d     # fresh start
```

### Where is my data stored?

Database files are stored in `./db/` relative to your install directory (e.g. `/opt/expensave/db/`). Back this directory up regularly to avoid data loss.
