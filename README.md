# WBO Whiteboard Studio for TOS 7 · Docker application

TOS 7 Docker application package for [WBO / WhiteBophir](https://github.com/lovasoa/whitebophir),
display name **WBO Whiteboard Studio** (package version `2.18.63.1`). App
Center installs it through DockerEngine and runs the upstream
`lovasoa/wbo:v2.18.63` image.

The display name includes a suffix so the application can be distinguished
from other WBO packages in the App Center.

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

Docker applications are installed by App Center from the online package; manual
installation of Docker applications is not supported. For local functional
validation, extract the package and run:

```bash
docker compose up -d
```

## Privacy

See [PRIVACY.md](PRIVACY.md) for data storage, retention, user rights, security
measures, third-party services and the deletion channel. The package contains
no telemetry and does not call third-party APIs at runtime.

## Uninstall and data

Boards and uploaded files are stored under
`/Volume1/DockerAppData/wbo/server-data`. A normal uninstall keeps this
directory so that boards survive reinstall. To remove all configuration and
board data, delete the boards through the web interface, uninstall with the
data-removal option, or remove `/Volume1/DockerAppData/wbo` manually. Back up
this directory before uninstalling if you want to keep the boards.

## Validation

- x86_64: direct Docker Compose validation with the exact final package and
  root-owned data directories: cold start became healthy, the web UI returned
  HTTP 200, the process ran as UID 1000, the data directory was writable, and a
  probe file in `server-data` survived stop/start and `down`/recreate.
- aarch64: build and static validation only; no ARM hardware was available.

## Notes

- The Web UI is plain HTTP. Put it behind a TLS-terminating reverse proxy before
  exposing it to the internet.
- No external database, Redis or object storage is used.
- Back up `DockerAppData/wbo/server-data` to back up all boards.
- The upstream image is used unmodified. The image version was updated to
  `v2.18.63`, which includes newer Node.js and Alpine base packages than earlier
  releases.
- The package does not include analytics or telemetry.

## License notices

- WBO / WhiteBophir is licensed under the GNU Affero General Public License
  v3.0 (AGPL-3.0). Copyright belongs to the WhiteBophir contributors.
  Upstream: <https://github.com/lovasoa/whitebophir>
- The full AGPL-3.0 license text is included in this repository as `LICENSE`.
- This TOS integration repository is licensed under AGPL-3.0.
- The container image includes Node.js, Alpine Linux packages and npm
  dependencies, each under its respective license.
- WBO and the WBO name and logo remain subject to the upstream project's terms.
  This package is an independent integration and is not affiliated with or
  endorsed by the upstream project.
- This repository distributes only the TOS integration files (compose/config
  metadata) and does not modify the upstream application.
