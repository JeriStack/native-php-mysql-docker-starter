# Security Policy

## Scope

`native-php-mysql-docker-starter` is a **local development starter template**. While it applies sensible baseline hardening out of the box, it is not a turnkey production deployment.

Specifically, the following defaults are intentional for local developer ergonomics and **must be changed or removed before any non-local deployment**:

- `display_errors = On` and `display_startup_errors = On` in [`docker/php/php.ini`](docker/php/php.ini)
- Example credentials in [`.env.example`](.env.example) (placeholders only—replace in `.env` and never commit `.env`)
- Bundled local admin/observability UIs (`phpmyadmin`, `prometheus`, `grafana`) bound to `127.0.0.1`
- HTTP without TLS termination on Nginx

## Built-In Local Security Controls

This starter includes the following baseline protections by default:

- **Localhost-only publishing:** All exposed host ports bind strictly to `127.0.0.1`.
- **Internal-only database & metrics endpoints:** MySQL (`3306`) is never published to the host, and Nginx `/stub_status` listens only on internal port `8081`.
- **Isolated webroot:** Nginx serves only `php/public/`; non-public PHP files placed under `php/` cannot be fetched directly over HTTP.
- **Hardened Nginx & PHP defaults:** `server_tokens off`, `HTTP_PROXY` cleared, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `expose_php = Off`, `PDO::ATTR_EMULATE_PREPARES => false`, and hardened session cookie flags (`HttpOnly`, `SameSite=Lax`, strict mode).
- **Safer MySQL init & exporter:** `01-create-exporter.sh` escapes `\` and `'` in `MYSQL_EXPORTER_PASSWORD`, uses `MYSQL_PWD` instead of CLI password arguments, and caps the exporter account to `MAX_USER_CONNECTIONS 3`.
- **Container & Prometheus hardening:** `no-new-privileges:true`, log rotation, memory limits, and Prometheus `--web.enable-lifecycle` disabled.

## Supported Versions

Security fixes are maintained on the default branch:

| Branch / Version | Supported |
|---|---|
| `main` (latest) | Yes |
| Older commits / forks | No |

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

Instead, report vulnerabilities privately using GitHub Security Advisories:

- **Private Vulnerability Reporting:** https://github.com/JeriStack/native-php-mysql-docker-starter/security/advisories/new

When reporting, please include:

- Affected file(s), service(s), or configuration snippet
- Clear reproduction steps or proof of concept
- Potential security impact and any suggested remediation

### Response Expectations

- **Initial acknowledgement:** Within 72 hours
- **Triage & fix target:** Critical/High issues prioritized promptly; coordinated disclosure once a fix is merged to `main`

## Production Hardening Checklist

Before adapting this stack for staging or production environments:

1. Replace all secrets with a secrets manager (never store production credentials in `.env` files on disk).
2. Terminate TLS/HTTPS with valid certificates (e.g., behind a reverse proxy or load balancer) and add HSTS + Content Security Policy headers.
3. Set `display_errors = Off` and `display_startup_errors = Off` in `docker/php/php.ini`.
4. Remove or network-restrict `phpmyadmin`, `prometheus`, and `grafana` behind authentication/VPN.
5. Enable automated, encrypted MySQL backups with regularly tested restore procedures.
6. Pin container image digests and maintain a regular patching schedule.
