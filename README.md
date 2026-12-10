# QuantDrive

**QuantDrive** (`drive.quantrinity.in`) is Quantrinity's Sovereign Cloud Drive & File Manager, built on the Apache-2.0 [gtsteffaniak/filebrowser](https://github.com/gtsteffaniak/filebrowser) (FileBrowser Quantum) upstream — with zero AGPL dependencies.

## Features

- **Sovereign Identity (QuantID OIDC + PKCE)**: Pre-wired for `https://id.quantmail.in/oidc` (`clientId: quantdrive`) with RFC 7636 `S256` PKCE support (`auth.methods.oidc.pkce: true`).
- **Cloudflare R2 & S3 Storage Mounts**: Designed to serve POSIX/FUSE-mounted Cloudflare R2 or SeaweedFS S3v4 object storage (`/mnt/quantdrive-r2`) with local NVMe index/thumbnail caching.
- **Modern Web File Manager**: Multi-source browsing, indexed search, granular ACLs and share links, WebDAV access, rich media/office/3D previews, and PWA support.
- **Single Binary + Web SPA**: Go backend (`backend/`) with an embedded Vue 3 + Vite frontend (`frontend/`), listening on port `3024` in production deployments.

## Quick Start

1. Mount your storage volume (e.g., Cloudflare R2 via `rclone mount` or SeaweedFS) at `/mnt/quantdrive-r2` and ensure `/var/cache/quantdrive` and `/var/lib/quantdrive` are writable on local SSD storage.
2. Review [`deploy/quantdrive.config.yaml`](deploy/quantdrive.config.yaml) and export `QUANTDRIVE_OIDC_CLIENT_SECRET` if using a confidential OIDC client.
3. Run QuantDrive pointing to the deployment config:

```bash
FILEBROWSER_CONFIG=./deploy/quantdrive.config.yaml ./filebrowser
```

The service listens on `0.0.0.0:3024` and serves `https://drive.quantrinity.in`.

## Repository Layout

- `backend/` — Go HTTP API, WebDAV, OIDC PKCE auth, SQLite indexing, and PWA manifest generator.
- `frontend/` — Vue 3 + TypeScript + Vite web interface.
- `deploy/quantdrive.config.yaml` — Pre-wired QuantID OIDC + R2/S3 mount configuration.
- `REPO_MANIFEST.json` — QuantOS service manifest (`web: 3024`, Apache-2.0 upstream).
- `LICENSE` & `NOTICES.txt` — Apache-2.0 license and upstream `gtsteffaniak/filebrowser` attribution.

## License

Licensed under the [Apache License, Version 2.0](LICENSE). Upstream attributions are preserved in [NOTICES.txt](NOTICES.txt).
