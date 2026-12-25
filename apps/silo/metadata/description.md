# Slio Media Server

Silo is a self-hosted multi-media streaming server designed to organize and stream your personal media library from a single interface.

### Supported Media Types
* **Video:** Movies and TV series with metadata fetching and hardware-accelerated transcoding support.
* **Reading & Audio:** Audiobooks, ebooks, manga, and podcasts.

### Key Features
* **Client Compatibility:** Built-in API compatibility for existing Jellyfin and Audiobookshelf mobile/TV clients.
* **All-in-One Architecture:** Powered by a Go backend and React web UI, with bundled PostgreSQL and Redis support inside the container.
* **Multi-Architecture:** Native `arm64` and `amd64` support, ready for Raspberry Pi 5 and standard x86 servers.

### Setup Notes
* **Media Paths:** Ensure your host media directory is readable by the container user (`PUID` / `PGID`).
* **Backup:** Keep a secure copy of your generated `SILO_SECRET_KEY` and `${APP_DATA_DIR}/config` directory before upgrading or migrating your instance.