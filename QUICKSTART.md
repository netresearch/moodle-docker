# Moodle Quick Start

Get Moodle running in under 5 minutes.

---

## Prerequisites

- **Docker** with **Docker Compose** 5.3.0 or later (the stack uses a
  `pre_start` hook to create the database)

```bash
# Verify installation
docker --version
docker compose version
```

---

## Quick Start

### 1. Clone this repository

```bash
git clone https://github.com/lufox-digital/moodle-docker.git
cd moodle-docker
```

### 2. Configure environment

```bash
# Creates .env with three random passwords and a self-signed TLS certificate
make setup

# Review the result
nano .env
```

> **Note:** nginx listens on 443 and will not start without a certificate in `docker/nginx/ssl/`. `make setup` creates
> a self-signed one; replace it for production, or put the stack behind Traefik.

To fill in `.env` by hand, replace the three `CHANGE_ME_...` placeholders with values from the alphanumeric alphabet —
a `base64` password can contain `/`, which breaks the `sed` that inserts it:

```bash
LC_ALL=C tr -dc 'A-Za-z0-9' < /dev/urandom | head -c 32
```

### 3. Start Moodle

```bash
make start          # or: docker compose up -d
```

> **Note:** The sources ship in the image; first startup only copies them into
> the code volume. Watch progress with: `docker compose logs -f moodle`

### 4. Create the Moodle database

The stack starts with an empty database. Create the site once:

```bash
make install ADMIN_PASS='<password>' ADMIN_EMAIL='<address>'
```

### 5. Access Moodle

Open your browser: **http://localhost** and sign in as `admin`.

---

## Development Profile

For development, start with the `dev` profile to include Mailpit (email catcher):

```bash
docker compose --profile dev up -d
```

Access Mailpit at: **http://localhost/mailpit/**

All emails sent by Moodle will be captured there instead of being delivered.

---

## Upgrading Moodle

To upgrade to a new Moodle version:

1. Edit `.env` and change `MOODLE_VERSION`:
   ```env
   MOODLE_VERSION=<version>
   ```

2. Set `ARG MOODLE_VERSION` and `ARG MOODLE_COMMIT` in
   `docker/moodle/Dockerfile` to the new release. The build checks out the
   tag and stops with "commit mismatch" when it does not match the pinned
   commit. The README section
   [Update Version and Commit Pin](README.md#2-update-version-and-commit-pin)
   shows how to resolve the commit.

3. Rebuild the image and restart the stack. The sources ship inside the image,
   so a rebuild is required — without it the container refuses to start:
   ```bash
   docker compose build moodle
   docker compose up -d
   ```

---

## Common Commands

```bash
# View logs
docker compose logs -f moodle

# Restart all services
docker compose restart

# Stop all services
docker compose down

# Stop and remove volumes (WARNING: deletes data)
docker compose down -v
```

---

## What's Running?

| Service  | Purpose           | Access              |
|----------|-------------------|---------------------|
| nginx    | Web server        | http://localhost    |
| moodle   | PHP-FPM app       | (internal)          |
| database | MariaDB           | (internal)          |
| valkey   | Cache & sessions  | (internal)          |
| ofelia   | Cron scheduler    | (internal)          |
| mailpit  | Mail catcher (`dev` or `mail` profile) | http://localhost/mailpit/ |

---

## Next Steps

- See `README.md` for full documentation
- Configure SSL with a reverse proxy for production
- Customize via environment variables in `.env`
