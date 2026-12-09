<div align="center">

<img src="docs/assets/logo.png" alt="Native PHP MySQL Docker Starter logo" width="128" height="128" />

# Native PHP + MySQL Docker Starter

**Framework-free PHP 8.4 + MySQL 8.4 Docker Compose starter with Nginx, phpMyAdmin, and pre-provisioned Prometheus & Grafana monitoring.**

[![Validate Stack](https://github.com/JeriStack/native-php-mysql-docker-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/JeriStack/native-php-mysql-docker-starter/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PHP 8.4](https://img.shields.io/badge/PHP-8.4--FPM-777BB4?logo=php&logoColor=white)](Dockerfile)
[![MySQL 8.4](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)](docker-compose.yml)
[![Nginx 1.28](https://img.shields.io/badge/Nginx-1.28-009639?logo=nginx&logoColor=white)](docker/nginx/default.conf)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](docker-compose.yml)

[Quick Start](#quick-start) · [Use This Template](#using-this-template-for-a-new-project) · [Architecture](#architecture) · [Services](#services--default-ports) · [Project Structure](#project-structure) · [Troubleshooting](#troubleshooting) · [Security](#security)

</div>

---

> [!IMPORTANT]
> **Local development baseline.** All published ports bind strictly to `127.0.0.1`, and MySQL stays private on the Docker network. Replace every placeholder password in `.env`, never commit `.env`, and review [SECURITY.md](SECURITY.md) before adapting this stack for production.

## Why This Starter

- **Zero host runtime setup** — Run native PHP 8.4, Nginx, MySQL 8.4, phpMyAdmin, Prometheus, and Grafana entirely in containers across Windows (WSL 2), macOS, and Linux.
- **Observability out of the box** — Pre-wired `mysqld-exporter`, `nginx-prometheus-exporter`, and `php-fpm_exporter` feeding a provisioned Grafana **Native PHP Stack Overview** dashboard.
- **Hardened local defaults** — Isolated `php/public/` webroot, internal-only `/stub_status` (`nginx:8081`), `PDO::ATTR_EMULATE_PREPARES => false`, hardened session cookies, `no-new-privileges`, log rotation, and real FastCGI `/ping` healthchecks.
- **Fast edit loop** — Source code is bind-mounted with OPcache timestamp validation enabled (`revalidate_freq = 0`), so PHP edits apply immediately without rebuilding.
- **CI-verified template** — Includes GitHub Actions validation for Compose config, `shellcheck`, JSON dashboards, PHP lint, and a live stack smoke test.

---

## Architecture

```mermaid
flowchart LR
  subgraph Host["Host (127.0.0.1 only)"]
    App["App :8080"]
    PMA["phpMyAdmin :8081"]
    PromUI["Prometheus :9090"]
    GrafUI["Grafana :3001"]
  end

  subgraph Stack["Docker Private Network (stack)"]
    Nginx["Nginx 1.28\n:80 app | :8081 /stub_status"]
    PHP["PHP 8.4-FPM\n:9000 FastCGI /status /ping"]
    MySQL[("MySQL 8.4\n:3306 internal")]
    PMASvc["phpMyAdmin 5.2"]
    NginxExp["nginx-exporter :9113"]
    PHPExp["php-fpm-exporter :9253"]
    MySQLExp["mysql-exporter :9104"]
    Prom["Prometheus"]
    Graf["Grafana"]
  end

  App --> Nginx
  Nginx --> PHP
  PHP --> MySQL
  PMA --> PMASvc --> MySQL

  NginxExp --> Nginx
  PHPExp --> PHP
  MySQLExp --> MySQL

  PromUI --> Prom
  Prom --> NginxExp
  Prom --> PHPExp
  Prom --> MySQLExp
  GrafUI --> Graf --> Prom
```

---

## Quick Start

### Prerequisites

- **Docker Engine + Docker Compose v2** (on Windows 11/macOS: [Docker Desktop](https://docs.docker.com/desktop/); on Windows, use the WSL 2 backend).

### 1. Clone the repository

```bash
git clone https://github.com/JeriStack/native-php-mysql-docker-starter.git
cd native-php-mysql-docker-starter
```

### 2. Create `.env`

**PowerShell (Windows):**

```powershell
Copy-Item .env.example .env
```

**Bash / Zsh (macOS, Linux, WSL):**

```bash
cp .env.example .env
```

Open `.env` and replace the example passwords with your own local values. You can also customize `TZ` (defaults to `UTC`) and host ports (`APP_PORT`, `PMA_PORT`, `PROMETHEUS_PORT`, `GRAFANA_PORT`).

### 3. Validate and start the stack

```bash
docker compose config --quiet
docker compose up -d --build --wait
docker compose ps
```

Open **http://localhost:8080** — you should see `MySQL connection: Connected`.

---

## Using This Template for a New Project

1. **Create your repository from this template**
   Click **Use this template → Create a new repository** on GitHub, then clone your new repository locally.
2. **Isolate the stack name & ports**
   - Change `name: native-php-mysql-stack` on line 1 of `docker-compose.yml` to your project's slug (e.g., `name: inventory-app`). This gives your project its own containers, bridge network, and `mysql_data` volume so it never collides with other projects.
   - Copy `.env.example` to `.env` and set your project's `MYSQL_DATABASE`, `MYSQL_USER`, passwords, `TZ`, and unique host ports (`APP_PORT`, `PMA_PORT`, `PROMETHEUS_PORT`, `GRAFANA_PORT`) if running multiple stacks side by side.
3. **Structure your PHP application**
   Keep publicly served files inside `php/public/` and private code outside it:
   ```text
   php/
   ├── config/
   │   └── database.php    # Private PDO helper (NOT web-accessible)
   ├── src/                # Private business logic, models, helpers
   └── public/
       ├── index.php       # Web entry point (http://localhost:8080)
       ├── assets/         # Public CSS, JS, images
       └── api/            # Public JSON endpoints
   ```
   Include private files from `php/public/*.php` using `require_once __DIR__ . '/../config/database.php';`.
4. **Seed your database schema**
   Create or import tables via phpMyAdmin (`http://localhost:8081`), or add a SQL file such as `docker/mysql/init/02-schema.sql` so fresh clones initialize your schema automatically on first startup.
5. **Add PHP extensions as needed**
   Append extensions to `docker-php-ext-install` in `Dockerfile` (for example `intl` or `exif`), then rebuild PHP:
   ```bash
   docker compose up -d --build php
   ```

---

## Services & Default Ports

| Service | Default URL | `.env` Port Var | Notes |
|---|---|---|---|
| **Native PHP App (Nginx)** | http://localhost:8080 | `APP_PORT` | Serves `php/public/index.php` and checks a PDO connection to MySQL. |
| **phpMyAdmin** | http://localhost:8081 | `PMA_PORT` | Sign in with `MYSQL_USER` / `MYSQL_PASSWORD` (use `root` only for admin tasks). |
| **Prometheus** | http://localhost:9090 | `PROMETHEUS_PORT` | Open **Status → Targets** to confirm `prometheus`, `mysql`, `nginx`, and `php-fpm` are `UP`. |
| **Grafana** | http://localhost:3001 | `GRAFANA_PORT` | Sign in with `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD`. |
| **MySQL 8.4** | *Internal only (`mysql:3306`)* | — | Intentionally not published to the host; accessed over the private `stack` network. |

Grafana automatically provisions the Prometheus data source and the starter dashboard under **Dashboards → Local Stack → Native PHP Stack Overview** (scrape target health, MySQL status, Nginx active connections, PHP-FPM active/idle processes, and PHP-FPM request rate).

---

## Project Structure

```text
.
├── .github/workflows/ci.yml             # CI validation + live smoke test
├── docker/
│   ├── grafana/
│   │   ├── dashboards/stack-overview.json
│   │   └── provisioning/                # Auto-provisioned datasource & dashboard
│   ├── mysql/init/01-create-exporter.sh # Creates capped least-privilege exporter user
│   ├── nginx/default.conf               # :80 app (64m upload) + :8081 internal /stub_status
│   ├── php/
│   │   ├── php.ini                      # Dev OPcache, ${TZ}, 64M uploads, hardened sessions
│   │   └── www.conf                     # PHP-FPM pool, /status, and /ping health probe
│   └── prometheus/prometheus.yml        # Scrape configuration for all 4 targets
├── docs/assets/logo.png                 # Project logo
├── php/
│   └── public/index.php                 # Web-accessible entry point (DOCUMENT_ROOT)
├── .env.example                         # Environment template (copy to .env)
├── Dockerfile                           # PHP 8.4-FPM Alpine + pdo_mysql, mysqli, opcache, fcgi
├── docker-compose.yml                   # Full 9-service stack with healthchecks & limits
├── SECURITY.md                          # Security policy & production hardening checklist
└── LICENSE                              # MIT License
```

> [!TIP]
> Put web-accessible files inside `php/public/`. Place private PHP code (`src/`, `config/`, `vendor/`, SQL files) directly under `php/` outside `php/public/` so Nginx cannot serve them over HTTP.

---

## Daily Commands

| Task | Command |
|---|---|
| Follow service logs | `docker compose logs -f php nginx mysql` |
| Lint PHP inside container | `docker compose exec php php -l /var/www/html/public/index.php` |
| Open MySQL CLI | `docker compose exec mysql mysql -u app_user -p app_db` |
| Rebuild after editing `Dockerfile` / `php.ini` / `www.conf` | `docker compose up -d --build php` |
| Stop stack (preserves DB, Prometheus & Grafana volumes) | `docker compose down` |
| **Destructive:** stop stack and wipe all volumes | `docker compose down -v` |

---

## Troubleshooting

<details>
<summary><strong><code>docker</code> or <code>docker compose</code> cannot connect to the daemon</strong></summary>

Start Docker Desktop (or the Docker Engine service) and wait until it shows **Engine running**, then run commands from the directory containing `docker-compose.yml`.

</details>

<details>
<summary><strong>App shows <code>MySQL connection: Unavailable</code></strong></summary>

Check container health and logs:

```bash
docker compose ps
docker compose logs php mysql
```

The official MySQL image applies `MYSQL_DATABASE`, `MYSQL_USER`, and password variables only when initializing an empty `mysql_data` volume. Editing `.env` later does not update credentials inside an existing volume.

</details>

<details>
<summary><strong>MySQL exporter target is down in Prometheus</strong></summary>

```bash
docker compose logs mysql mysql-exporter
```

`docker/mysql/init/01-create-exporter.sh` runs only on first initialization of an empty `mysql_data` volume. If your volume predates this script, create the `exporter` user manually with `PROCESS`, `REPLICATION CLIENT`, `SELECT` privileges and `WITH MAX_USER_CONNECTIONS 3`.

</details>

<details>
<summary><strong>Grafana login fails after changing <code>.env</code></strong></summary>

Grafana stores its admin password inside `grafana_data` on first startup. Sync it to your current `.env` password without touching MySQL:

```bash
docker compose up -d grafana
docker compose exec grafana sh -c 'grafana cli admin reset-admin-password "$GF_SECURITY_ADMIN_PASSWORD"'
```

</details>

<details>
<summary><strong>A host port (8080, 8081, 9090, or 3001) is already in use</strong></summary>

Override `APP_PORT`, `PMA_PORT`, `PROMETHEUS_PORT`, or `GRAFANA_PORT` in `.env` and run `docker compose up -d`—no need to edit `docker-compose.yml`.

</details>

<details>
<summary><strong>Nginx returns <code>502 Bad Gateway</code></strong></summary>

Wait until `php` reports `healthy` in `docker compose ps`, and inspect `docker compose logs nginx php`. Confirm `docker/php/www.conf` uses `listen = 9000` and `docker/nginx/default.conf` uses `fastcgi_pass php:9000`.

</details>

---

## Security

Please read [SECURITY.md](SECURITY.md) for:

- Built-in local security controls and scope
- How to report vulnerabilities privately via GitHub Security Advisories
- Pre-production hardening checklist (TLS, secrets management, disabling `display_errors`, restricting admin/metrics UIs, and backups)

---

## Official References

- [Docker Desktop](https://docs.docker.com/desktop/) · [Docker Compose Specification](https://docs.docker.com/reference/compose-file/services/)
- [PHP Official Image](https://hub.docker.com/_/php) · [MySQL Official Image](https://hub.docker.com/_/mysql/) · [phpMyAdmin Official Image](https://hub.docker.com/_/phpmyadmin)
- [Prometheus](https://prometheus.io/docs/introduction/first_steps/) · [mysqld_exporter](https://github.com/prometheus/mysqld_exporter) · [nginx-prometheus-exporter](https://github.com/nginx/nginx-prometheus-exporter) · [php-fpm_exporter](https://github.com/hipages/php-fpm_exporter)
- [Grafana Docker](https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/) · [Grafana Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)

---

## License

Released under the [MIT License](LICENSE).
