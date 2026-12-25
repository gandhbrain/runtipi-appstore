# Silo

Silo is a self-hosted media server. This Runtipi app follows the upstream single-container Docker deployment and stores Silo state under the app's persistent data directory.

## Setup

- Provide a unique `SECRET_KEY`. Upstream documents `openssl rand -base64 48` as a way to generate one. Keep a separate backup of the key; encrypted credentials cannot be recovered without it.
- Set the absolute host path containing your media. The app mounts it read-only at `/mnt/media` inside Silo. The default host path is `/s3/media`.
- Confirm the configured `PUID` and `PGID` can read the media directory. FUSE mounts may need an access configuration that permits the container user to read them.
- Keep the omnibus image's `/config` on Runtipi's local app storage. It contains PostgreSQL and Redis data as well as Silo state, and the bundled services use separate Unix accounts. Use Silo's native S3 storage and backup settings for app-owned objects in a bucket prefix; do not put `/config` on an rclone FUSE mount.
- The web UI is routed by Runtipi to Silo's internal port 8080. The compatibility TCP ports and direct-streaming UDP port are also published on the Docker host; any upstream firewall must allow the client traffic you intend to use.

This app omits `NET_ADMIN` and disables Silo's optional BBR and TCP send-buffer changes. The upstream project is in pre-release development; review its release notes before updating. This app definition has been installed and checked on a Runtipi 4.13.0 instance.
