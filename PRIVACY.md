# WBO Whiteboard Studio Privacy Policy

Effective date: 2026-12-19

This privacy policy describes the TOS 7 application package **WBO Whiteboard
Studio** (`wbo`). It covers the integration files in this repository and the
container configuration they deploy. WBO (WhiteBophir) itself is an upstream
open-source project; its own documentation and privacy practices also apply.

## 1. Scope

The application package runs WBO in one non-root container. The package itself
does not operate a remote service, does not create an account, does not include
analytics or telemetry, and does not send application data to the publisher or
to TerraMaster.

## 2. Data stored by the application

WBO stores board content and related files in the application data directory on
the NAS:

- board files and any uploaded images under
  `/Volume1/DockerAppData/wbo/server-data`, mounted as
  `/opt/app/server-data` in the container;
- container logs managed by Docker with the configured `json-file` rotation
  (`max-size=10m`, `max-file=3`);
- an optional JWT signing secret only if the user explicitly sets
  `AUTH_SECRET_KEY` in a customized deployment.

The data stays on the NAS. It is not uploaded to the publisher.

## 3. Retention

Data is retained until the user deletes it. The application does not apply an
automatic retention period. Backups are the user's responsibility.

## 4. User rights and deletion channel

The user can:

- view, create and delete boards through the WBO web interface;
- delete individual board files or all stored data by editing the data
  directory;
- remove all configuration and user data by removing
  `/Volume1/DockerAppData/wbo`, or by uninstalling the application and choosing
  to delete data (`clean=true`).

A normal uninstall (`clean=false`) intentionally retains the data directory so
that boards survive uninstall and reinstall. To remove everything, choose the
data-removal option during uninstall, delete the boards through the web UI, or
remove the data directory manually.

To request information about this policy, open an issue at:

<https://github.com/untank/tos-wbo/issues>

## 5. Security measures

- The app container runs as UID/GID `1000:1000`, not as root, with
  `no-new-privileges` enabled.
- The container does not use privileged mode or host networking.
- The data directory is owned by the container user and should be writable only
  by that user.
- Container logs are rotated to limit disk usage.
- WBO has **no built-in login by default**. Anyone who can reach the web port
  can open and draw on boards. Use the application only on a trusted LAN, place
  it behind an authenticating reverse proxy, or configure WBO's optional JWT
  authentication (`AUTH_SECRET_KEY`) before exposing it to untrusted networks.
- The web UI is plain HTTP. Use a TLS-terminating reverse proxy before exposing
  it online.
- The user is responsible for network exposure, reverse proxy configuration and
  any optional JWT secret.

## 6. Third-party services and API disclosure

The package does not call third-party APIs at runtime, does not include
telemetry or analytics, and does not configure external CDNs or tracking
services. The following interactions can occur:

| Service | When it is contacted | Data involved | Destination / region |
|---|---|---|---|
| Container image registry (Docker Hub) | Container image pull when the package is installed or recreated by DockerEngine | Standard registry request metadata (for example IP address and requested image tag) | Docker Hub infrastructure, global CDN |
| Browsers of the user's collaborators | A user or collaborator opens a board URL | Board identifiers and board content exchanged with the NAS over the network | The NAS address configured by the user and the collaborator's own network |
| User-configured reverse proxy or authentication gateway | The user publishes the web UI through that component | HTTP requests and authentication data handled by the user's proxy | The proxy configuration chosen by the user |

No data is sent to the publisher. The package does not sell, rent or share
application data.

## 7. Data sharing

The package does not sell, rent, or share application data. Data is shared only
with users the owner invites by sharing a board link or with components the
user configures, such as a reverse proxy or authentication gateway.

## 8. Changes to this policy

Material changes will be published in this repository and noted in the
application release notes.

## 9. License notices and attribution

- WBO / WhiteBophir is licensed under the GNU Affero General Public License
  v3.0 (AGPL-3.0). Source: <https://github.com/lovasoa/whitebophir>
- The TOS integration files in this repository are licensed under the GNU
  Affero General Public License v3.0. See `LICENSE`.
- The container image includes Node.js, Alpine Linux packages and npm
  dependencies under their respective licenses. The image is used unmodified
  from Docker Hub (`lovasoa/wbo:v2.18.63`).
- WBO and the WBO name and logo remain subject to the upstream project's
  terms. This package is an independent integration and is not affiliated with
  or endorsed by the upstream project.
- This package distributes only the TOS integration files (compose and metadata)
  and does not modify the upstream application.

## 10. Contact

Publisher: Lesmor

Issues and privacy questions:

<https://github.com/untank/tos-wbo/issues>
