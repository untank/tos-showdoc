# ShowDoc 3.9.8-1 for TOS 7

TOS 7 Docker application package (four files) for [ShowDoc](https://github.com/star7th/showdoc),
an open-source online documentation and knowledge base for teams.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `showdoc_x86_64.tar.gz` | `2dfea626c9796c8e5a35c3255c2e6b89fb73cc087e9b96652ab6d82c95d6dc28` |
| aarch64 | `showdoc_aarch64.tar.gz` | `4c7a09546bf3100f7b6b00a9e33c4fcd39c7ae7492770428ab26aae6c408d923` |

## Details

- Upstream image: `star7th/showdoc:v3.9.8` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `showdoc`; `depend`: `["DockerEngine"]`
- Web UI: host `18092` → container `8080`
- Container user: `1000:1000` (non-root)
- Data: `/Volume1/DockerAppData/showdoc/html` → `/var/www/html`
- Features: Markdown documentation, document trees and permissions, revision
  history, comments, attachments and images, API docs and team collaboration.

## Non-root implementation

The upstream image's entrypoint auto-elevates to root with `gosu` and starts
supervisord. This package bypasses it and runs nginx and php-fpm directly as
UID 1000, with generated configs under `/tmp`. On every start, application
files are synced from `/showdoc_data/html` to `/var/www/html`, excluding
`Sqlite/` and `Public/Uploads/` to preserve data.

The upstream daily database backup loop and mock service are not started.
Back up `/Volume1/DockerAppData/showdoc/html` yourself.

## First start

```bash
sudo mkdir -p /Volume1/DockerAppData/showdoc/html
sudo chown -R 1000:1000 /Volume1/DockerAppData/showdoc/html
```

The first visit redirects to the install wizard; create the administrator
account and complete the initialization.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start and restart both healthy, the
  install wizard returns HTTP 200, nginx/php-fpm run as UID 1000, and the
  SQLite database hash persists across restart.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream ShowDoc is released under **Apache-2.0** with an additional copyright
notice: the official site and author retain copyright, and the copyright
information/links in the UI must be retained unless written permission is
obtained to remove them. See the upstream repository:
<https://github.com/star7th/showdoc>. This package distributes only the TOS
integration files and does not modify the upstream application or UI.
