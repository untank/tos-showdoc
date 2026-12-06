# ShowDoc for TOS 7 · Docker application

TOS 7 Docker application package for [ShowDoc](https://github.com/star7th/showdoc)
(package version `3.9.8-1`). App Center installs it through DockerEngine and
runs the upstream `star7th/showdoc:v3.9.8` image.

ShowDoc is an open-source online documentation and knowledge base for teams:
API docs, data dictionaries, technical documentation and internal wikis, with
Markdown editing, document trees and permissions, revision history, comments,
attachments and API debugging.

## Package

```text
showdoc_<arch>.tar.gz
├── config.ini
├── showdoc.lang
├── showdoc.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `showdoc`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18092`, protocol `http`
- Web: host `18092` → container `8080`
- Data: `/Volume1/DockerAppData/showdoc/html` → `/var/www/html`
- Container user: `1000:1000` (non-root)

## Non-root implementation

The upstream image's entrypoint auto-elevates to root with `gosu` and then
starts supervisord (nginx + php-fpm). This package bypasses that entrypoint and
runs both services as UID/GID `1000:1000`:

- `php-fpm` listens on `127.0.0.1:9000` with a generated pool config;
- `nginx` listens on container port `8080` with a generated config;
- on every start, `rsync` syncs the application from `/showdoc_data/html` to
  `/var/www/html`, excluding `Sqlite/` and `Public/Uploads/` to preserve data.

The upstream image's daily database backup loop and mock service are not
started. Back up `/Volume1/DockerAppData/showdoc/html` yourself (volume
snapshot or file copy).

## First start

```bash
sudo mkdir -p /Volume1/DockerAppData/showdoc/html
sudo chown -R 1000:1000 /Volume1/DockerAppData/showdoc/html
```

Open `http://<NAS>:18092`; the first visit redirects to the install wizard.
Create the administrator account and complete the initialization there.

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

## Install

Docker applications are installed by App Center from the online package; the
local `/app/install/manual` path does not support Docker applications. For
local functional validation, extract the package and run `docker compose up -d`.

## Validation

- x86_64: validated on TOS 7.1.0498-beta / App Center 1.1.0012 with the final
  package SHA-256; cold start and restart both healthy, the install wizard
  returns HTTP 200, nginx/php-fpm run as UID 1000, and the SQLite database
  persists across restart.
- aarch64: build and static validation only; no ARM hardware was available.

## Notes

- The UI is plain HTTP. Put it behind a TLS-terminating reverse proxy before
  exposing it to the internet.
- nginx denies direct access to `Sqlite/`, `Public/Uploads/` and `server/bin/`
  to protect the database and executable files.
- Back up the data volume regularly; the upstream automatic backup job is not
  running in this non-root setup.

## License

Upstream ShowDoc is released under **Apache-2.0** with an additional copyright
notice: the official site and author retain copyright, and the copyright
information/links in the UI must be retained unless written permission is
obtained to remove them. See `LICENSE` and
<https://github.com/star7th/showdoc>. This repository distributes only the TOS
integration files and does not modify the upstream application or its UI.
