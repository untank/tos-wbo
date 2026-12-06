# WBO for TOS 7 · Docker application

TOS 7 Docker application package for [WBO / WhiteBophir](https://github.com/lovasoa/whitebophir)
(package version `2.18.48-1`). App Center installs it through DockerEngine and
runs the upstream `lovasoa/wbo:v2.18.48` image.

WBO is a free and open-source online collaborative whiteboard. Several people
can draw on the same board at the same time, with shareable board links,
unlimited canvases, image import, PNG export and optional JWT authentication.
It runs as a single non-root container with no database or account system.

## Package

```text
wbo_<arch>.tar.gz
├── config.ini
├── wbo.lang
├── wbo.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `wbo`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18102`, protocol `http`
- Web: host `18102` → container `8080`
- Board data: `/Volume1/DockerAppData/wbo/server-data` → `/opt/app/server-data`
- Container user: `1000:1000` (non-root, as set by the upstream image)

## Port override

The upstream image defaults to `PORT=80`, which is a reserved system port on
TOS. This package sets `PORT=8080` and maps host port `18102` to container port
`8080`; the container never binds port 80.

## First start

For a direct `docker compose` test, create the data directory and give it to
UID/GID 1000 first:

```bash
sudo mkdir -p /Volume1/DockerAppData/wbo/server-data
sudo chown -R 1000:1000 /Volume1/DockerAppData/wbo
```

App Center resolves the container user and applies the same ownership during
installation, so no manual step is normally required there.

Open `http://<NAS>:18102`. The front page lists public boards and lets you
create a new board. Boards are stored as files under
`/Volume1/DockerAppData/wbo/server-data`.

## Access control

WBO has **no built-in login by default**. Anyone who can reach port `18102`
can open and draw on boards. Run it only on a trusted LAN, or place an
authenticating reverse proxy in front of it. WBO also supports optional JWT
authentication through `AUTH_SECRET_KEY`; see the upstream documentation before
enabling it, because clients then need a valid token.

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
  package SHA-256; cold start and restart both healthy, web UI returns HTTP 200,
  the process runs as UID 1000, the data directory is writable, and boards
  persist across stop/start and container removal/recreation.
- aarch64: build and static validation only; no ARM hardware was available.

## Notes

- The Web UI is plain HTTP. Put it behind a TLS-terminating reverse proxy before
  exposing it to the internet.
- No external database, Redis or object storage is used.
- Back up `DockerAppData/wbo/server-data` to back up all boards.
- This package distributes the unmodified upstream image and only the TOS
  integration files.

## License

Upstream WBO is licensed under **AGPL-3.0**. The full license text is in
`LICENSE`; the corresponding source is
<https://github.com/lovasoa/whitebophir>. This repository distributes only the
TOS integration files (compose/config metadata) and does not modify the
upstream application.
