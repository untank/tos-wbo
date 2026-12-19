# WBO Whiteboard Studio 2.18.63.1 for TOS 7

TOS 7 Docker application package (four files) for
[WBO / WhiteBophir](https://github.com/lovasoa/whitebophir). Upstream WBO is
updated to **2.18.63**.

The display name is now **WBO Whiteboard Studio**, so the application can be
distinguished from other WBO packages in the App Center.

## Changes

- Upgraded the upstream image from `lovasoa/wbo:v2.18.48` to the latest
  `lovasoa/wbo:v2.18.63`, which includes Node.js 26.15.0 and refreshed Alpine
  base packages, to address high-severity component vulnerabilities.
- Changed the display name to **WBO Whiteboard Studio** in all language
  sections.
- Added `PRIVACY.md` covering data location, retention, user rights, security
  measures, third-party sharing and the deletion channel. `config.ini.help`
  now points to it.
- Added license and third-party component notices and attribution for the
  upstream AGPL-3.0 project and the components bundled in the container image.
- Documented uninstall data handling: a normal uninstall retains
  `DockerAppData/wbo/server-data` so boards survive reinstall. Choosing the
  data-removal option during uninstall, deleting boards through the web UI, or
  removing that directory removes all configuration and board data.
- Confirmed the package has no telemetry and does not call third-party APIs at
  runtime.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `wbo_x86_64.tar.gz` | `176fa14285a41bb0b8d48d624c334ed75b448b7b266ebf1b1ddd0e5295e53f40` |
| aarch64 | `wbo_aarch64.tar.gz` | `7b5d8d9531f8f9885fcd8230263b07b2fed166c7067e2201c7f412826f26301e` |

## Details

- Upstream image: `lovasoa/wbo:v2.18.63` (Docker Hub, `linux/amd64` and
  `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `wbo`; `depend`: `["DockerEngine"]`; `relation`: `["docker", "DockerEngine"]`
- Web UI: host `18102` → container `8080`, plain HTTP
- Container user: `1000:1000` (non-root, as set by the upstream image)
- Board data: `/Volume1/DockerAppData/wbo/server-data` → `/opt/app/server-data`
- The upstream image defaults to `PORT=80`; this package overrides it to
  `PORT=8080` so the container never binds a reserved system port.

## Validation

- x86_64: full direct Docker Compose lifecycle on a TOS 7.1 test environment
  with root-owned data directories: cold start became healthy, the web UI
  returned HTTP 200 with the WBO title, the process ran as UID 1000, the data
  directory was writable, and a probe file in `server-data` survived
  stop/start and container removal/recreation.
- aarch64: build and static validation only; no ARM hardware was available.

## Access control

WBO has **no built-in login by default**. Anyone who can reach port `18102`
can open and draw on boards. Run it only on a trusted LAN, or put an
authenticating reverse proxy in front. Optional JWT authentication is available
through `AUTH_SECRET_KEY`; clients then need a valid token.

## Privacy

See [PRIVACY.md](PRIVACY.md) for data storage, retention, user rights, security
measures, third-party services and the deletion channel.

## License

Upstream WBO / WhiteBophir is licensed under **AGPL-3.0**. Source:
<https://github.com/lovasoa/whitebophir>. The full license text is included in
this repository as `LICENSE`. This package distributes only the TOS
integration files and does not modify the upstream application.
