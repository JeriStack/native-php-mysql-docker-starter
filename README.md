# Native PHP + MySQL + phpMyAdmin + Nginx + Prometheus + Grafana

A local development stack using plain/native PHP (no framework), PHP-FPM, Nginx, MySQL 8.4, phpMyAdmin, Prometheus, and Grafana. Docker runs the Linux containers, so you do not need to install PHP, MySQL, Nginx, Prometheus, or Grafana directly on your host machine.

> **Local development only.** This starter binds web dashboards strictly to `127.0.0.1`, but the example passwords are not production secrets. Replace them before use, never commit `.env`, and do not expose phpMyAdmin, Prometheus, or Grafana directly to the public Internet.

## 1. Prerequisites

- Docker Engine + Docker Compose v2 (on Windows 11/macOS: Docker Desktop; on Windows, use the WSL 2 backend).
- Verify Docker is available in your terminal:

  ```bash
  docker --version
  docker compose version
  docker version
  ```

If `docker version` cannot contact the daemon, start Docker Desktop (or the Docker service) and retry. Docker Desktop installation guide: https://docs.docker.com/desktop/

## 2. Clone the project

```bash
git clone https://github.com/JeriStack/native-php-mysql-docker-starter.git
cd native-php-mysql-docker-starter
```

Open the folder in your editor (e.g., VS Code) and run all Docker Compose commands from this directory where `docker-compose.yml` lives.

## 3. Create local environment settings

**PowerShell (Windows):**

```powershell
Copy-Item .env.example .env
```

**Bash / Zsh (macOS, Linux, WSL):**

```bash
cp .env.example .env
```

Open `.env` and replace every example password with your own local value. You can also customize `TZ` (defaults to `UTC`) and published host ports (`APP_PORT`, `PMA_PORT`, `PROMETHEUS_PORT`, `GRAFANA_PORT`). `.env` is ignored by Git.

The file supplies:

- Container timezone (`TZ`) and optional host port overrides
- MySQL root password
- Application database, user, and password
- MySQL metrics exporter password (safely escaped by the MySQL init script)
- Grafana administrator username and password

The application connects using the least-privileged application account, not the MySQL root account.

## 4. Validate and start the stack

Run these in the project directory:

```bash
docker compose config --quiet
docker compose up -d --build
```

The first launch downloads the images and builds the PHP-FPM image; it can take a few minutes. Check service health:

```bash
docker compose ps
```

To follow logs during first startup:

```bash
docker compose logs -f mysql php nginx mysql-exporter nginx-exporter php-fpm-exporter prometheus grafana
```

Press **Ctrl+C** to stop following logs without stopping the containers.

## 5. Open the services

| Service | Default URL | Notes |
|---|---|---|
| Native PHP app served by Nginx | http://localhost:8080 | Sample page checks a PDO connection to MySQL. |
| phpMyAdmin | http://localhost:8081 | Sign in using `MYSQL_USER`/`MYSQL_PASSWORD` from `.env`; use `root` only for administration. |
| Prometheus | http://localhost:9090 | Open **Status → Targets** and confirm all 4 targets (`prometheus`, `mysql`, `nginx`, `php-fpm`) are `UP`. |
| Grafana | http://localhost:3001 | Sign in with `GRAFANA_ADMIN_USER`/`GRAFANA_ADMIN_PASSWORD` from `.env`. |

Grafana's Prometheus data source and the **Native PHP Stack Overview** dashboard (scrape health, MySQL, Nginx, and PHP-FPM panels) are provisioned automatically under **Dashboards → Local Stack → Native PHP Stack Overview**.

For MySQL command-line access inside the container:

```bash
docker compose exec mysql mysql -u app_user -p app_db
```

Enter `MYSQL_PASSWORD` from `.env` when prompted (replace `app_user`/`app_db` if you changed them in `.env`). MySQL port `3306` is intentionally **not published to the host**; other services reach it through Docker's private `stack` network.

## 6. Project structure and where to put your PHP code

- `php/public/index.php` is the web-accessible entry point (`root /var/www/html/public;`).
- Place non-public PHP code (helpers, configuration, `src/`, `vendor/`) directly under `php/` outside `php/public/` so Nginx cannot serve those files directly over HTTP.
- `Dockerfile` installs `pdo_mysql`, `mysqli`, `opcache`, and `fcgi` (used for the PHP-FPM `/ping` healthcheck).
- `docker/nginx/default.conf` serves `php/public/` on port `80` (`client_max_body_size 64m` to match PHP's 64 MB upload limit) and exposes `/stub_status` only on internal port `8081` for `nginx-exporter`.
- `docker/php/www.conf` configures the PHP-FPM pool, `/status` for monitoring, and `/ping` for container healthchecks.
- `docker/php/php.ini` sets dev-friendly OPcache/error defaults, `${TZ}`, 64 MB upload limits, and hardened session cookie settings.
- `docker/prometheus/prometheus.yml` sets scrape targets.
- `docker/grafana/provisioning/` and `docker/grafana/dashboards/` provision the Prometheus data source and starter dashboard.

Edit PHP files under `php/`; the directory is bind-mounted into the running container, so code changes take effect without rebuilding. Rebuild if you change `Dockerfile`, `docker/php/php.ini`, or `docker/php/www.conf`:

```bash
docker compose up -d --build php
```

## 7. Stop, restart, and remove

Stop containers while preserving database, metrics, and Grafana volumes:

```bash
docker compose down
```

Start again:

```bash
docker compose up -d
```

**Destructive:** remove containers *and* all named volumes (erases the MySQL database, Prometheus metrics, and Grafana state):

```bash
docker compose down -v
```

Only run `down -v` when you intentionally want to wipe stored data.

## 8. Common troubleshooting

### `docker` or `docker compose` is not recognized / cannot connect
Start Docker Desktop (or the Docker daemon) and wait until the engine is running. Confirm you are running commands in the project directory containing `docker-compose.yml`.

### The app shows a database connection error
Check container status and logs:

```bash
docker compose ps
docker compose logs php mysql
```

Confirm `.env` values match. The official MySQL image applies `MYSQL_DATABASE`, `MYSQL_USER`, and password variables only when initializing an empty database volume; changing `.env` later does not update credentials inside an existing volume.

### MySQL exporter is unhealthy or Prometheus says the MySQL target is down
Check:

```bash
docker compose logs mysql mysql-exporter
```

The initialization hook (`docker/mysql/init/01-create-exporter.sh`) runs only when MySQL initializes an empty data volume. If your database volume predates this script, create the `exporter` user manually with `PROCESS`, `REPLICATION CLIENT`, `SELECT` privileges and `WITH MAX_USER_CONNECTIONS 3`.

### Nginx shows `502 Bad Gateway`

```bash
docker compose logs nginx php
```

Wait until `php` is healthy, and confirm `docker/php/www.conf` has `listen = 9000` and `docker/nginx/default.conf` uses `fastcgi_pass php:9000`.

### A host port is already in use
Override the port in `.env` (`APP_PORT`, `PMA_PORT`, `PROMETHEUS_PORT`, or `GRAFANA_PORT`) and restart with `docker compose up -d`—no need to edit `docker-compose.yml`.

### Grafana login doesn't match the new `.env` password
If the Grafana volume already exists, changing `GRAFANA_ADMIN_PASSWORD` in `.env` does not reset the stored admin password. Use Grafana's CLI password reset (`docker compose exec grafana grafana cli admin reset-admin-password <new-password>`) or recreate only the Grafana volume.

## 9. Before a real deployment

This configuration is a local development baseline—not a production deployment. Before deploying externally, disable `display_errors`/`display_startup_errors`, use managed secrets, enable HTTPS/TLS, restrict or remove phpMyAdmin and monitoring endpoints from public access, configure automated database backups and tested restores, pin image digests or maintain a controlled patch policy, and enforce network/firewall controls.

## License

Released under the [MIT License](LICENSE).

## Official references

- Docker Desktop: https://docs.docker.com/desktop/
- Docker Compose services and health checks: https://docs.docker.com/reference/compose-file/services/
- Official PHP image / PHP-FPM: https://hub.docker.com/_/php
- Official MySQL image and initialization variables: https://hub.docker.com/_/mysql/
- Official phpMyAdmin image: https://hub.docker.com/_/phpmyadmin
- Prometheus configuration: https://prometheus.io/docs/introduction/first_steps/
- MySQL exporter and required grants: https://github.com/prometheus/mysqld_exporter
- NGINX Prometheus exporter: https://github.com/nginx/nginx-prometheus-exporter
- PHP-FPM exporter: https://github.com/hipages/php-fpm_exporter
- Grafana Docker installation: https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/
- Grafana provisioning: https://grafana.com/docs/grafana/latest/administration/provisioning/
