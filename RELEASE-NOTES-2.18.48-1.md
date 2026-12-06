# WBO 2.18.48-1 for TOS 7

TOS 7 Docker application package (four files) for
[WBO / WhiteBophir](https://github.com/lovasoa/whitebophir), a free and
open-source online collaborative whiteboard.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `wbo_x86_64.tar.gz` | `f0870637444a0ec2c280648bdc37b5a525d5493b97fbad5535be887beecaf1b5` |
| aarch64 | `wbo_aarch64.tar.gz` | `af5f4cf65e1f1463987f110dba6deadb8f419b0a10cc12b1b752c4e0b8eee0e4` |

## Details

- Upstream image: `lovasoa/wbo:v2.18.48` (Docker Hub, `linux/amd64` and
  `linux/arm64`), manifest list digest
  `sha256:c38a00154e8c51fbdbd7e7c73635c97f8b39575b3f3d048edf089c64d1a4df91`
- `application_type`: `docker`; `compose_project`: `wbo`; `depend`: `["DockerEngine"]`
- Web UI: host `18102` → container `8080`
- Container user: `1000:1000` (non-root, as set by the upstream image)
- Board data: `/Volume1/DockerAppData/wbo/server-data` → `/opt/app/server-data`
- The upstream image defaults to `PORT=80`; this package overrides it to
  `PORT=8080` so the container never binds a reserved system port.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the exact asset above: cold start became healthy, web UI
  returned HTTP 200 with the WBO title, the process ran as UID 1000, the
  container listened on 8080, the data directory was writable, and a probe file
  in `server-data` survived stop/start and container removal/recreation. No
  privileged mode, host network or root process was used.
- aarch64: build and static validation only; no ARM hardware was available.

## Access control

WBO has **no built-in login by default**. Anyone who can reach port `18102` can
open and draw on boards. Run it only on a trusted LAN, or put an authenticating
reverse proxy in front. Optional JWT authentication is available through
`AUTH_SECRET_KEY`; clients then need a valid token.

## License

Upstream WBO is licensed under **AGPL-3.0**. Source:
<https://github.com/lovasoa/whitebophir>. The full license text is included in
this repository as `LICENSE`. This package distributes only the TOS
integration files and does not modify the upstream application.
