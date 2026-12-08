This page is a short map of the installation, update and backup steps. The full, maintained instructions live in the [deployment guide](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md) in the repository. Each section below links straight to the matching part of that guide.

## Before you start

- You need Docker with Compose v2 on an `amd64` or `arm64` machine.
- Always install a **release** (for example `v0.28.0`), not the development branch. The latest version is on the [Releases page](https://github.com/madcoda9000/KeePort/releases).
- Not sure which path fits? See [Choose your path](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-choose-your-path) and [How the pieces fit together](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-how-the-pieces-fit-together).

## Install

| You run | Guide |
|---|---|
| Synology NAS with DSM 7.2 or later | [Synology DSM](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-synology-dsm) |
| QNAP NAS with QTS 5 or QuTS hero | [QNAP QTS / QuTS hero](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-qnap-qts--quts-hero) |
| Linux server or VPS | [Linux server (Caddy / nginx)](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-linux-server-caddy--nginx) |

After the installation, continue with [First steps](First-Steps).

## The ready-made image

*Since 0.28.*

Every release is published as a ready-made image, so nothing is built on your NAS or server:

| Registry | Image |
|---|---|
| GitHub (default) | `ghcr.io/madcoda9000/keeport` |
| Docker Hub | `madcoda9000/keeport` – also found by the registry search of the Synology Container Manager |

- The quickest install needs only two files from the release: `docker-compose.yml` and `.env.example` (saved as `.env`), then `docker compose up -d`. The commands are in the [Quickstart](https://github.com/madcoda9000/KeePort#-quickstart) of the README.
- To use Docker Hub, set `KEEPORT_IMAGE=docker.io/madcoda9000/keeport` in `.env`.
- [The image](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-the-image) in the deployment guide explains the tags, how to check which commit an image was built from (`gh attestation verify`) and how to build the image yourself instead.

## Ports and the admin console

KeePort uses two ports:

| Port | Serves | Who should reach it |
|---|---|---|
| `8080` (configurable) | Web vault and WebDAV | Your devices, through HTTPS if anything leaves your LAN |
| `8081` (configurable) | Admin console, always over HTTPS with a self-signed certificate | Only you, from your LAN or a VPN. Never the internet. |

If a port is already used on your NAS or server (Docker reports `port is already allocated`), choose another host port in `.env`: `KEEPORT_HTTP_HOST_PORT` for the web vault and WebDAV, `KEEPORT_ADMIN_HOST_PORT` for the admin console, e.g. `KEEPORT_ADMIN_HOST_PORT=8444`. The admin console is then at `https://<host>:8444/admin`. See [Ports already in use](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#ports-already-in-use).

- [Who can reach the admin console?](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#who-can-reach-the-admin-console) – what `KEEPORT_ADMIN_BIND` does and why a VPS needs `127.0.0.1`.
- [The admin certificate warning](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#the-admin-certificate-warning) – why your browser warns once and how to check the fingerprint.

## Secure connection (HTTPS)

Browsers only allow the encryption functions KeePort needs over HTTPS or on `http://localhost`. Without HTTPS you can sign in to the web vault, but you cannot unlock a vault.

- [Secure connection required](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-secure-connection-required) – which actions need HTTPS and the ways to get it.
- HTTPS with the [Synology reverse proxy](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#4-https-with-the-dsm-reverse-proxy), the [QNAP reverse proxy](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#4-https-with-the-qts-reverse-proxy), or [Caddy / nginx](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-linux-server-caddy--nginx).

## Reverse proxy

If a reverse proxy sits in front of KeePort, tell KeePort to trust it. Otherwise all devices share one rate-limit quota and the WebDAV log shows only the proxy's address.

- [Trust your reverse proxy](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-trust-your-reverse-proxy) – `KEEPORT_TRUSTED_PROXIES=gateway` for a proxy on the same host, or the proxy's address.

## Updating

- [Updating](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-updating) – the update script for Synology and QNAP (with backup and automatic rollback), updating by hand, and the Linux steps.
- Since 0.28 the update script downloads the image of the new release instead of building it, so an update takes seconds. The first update from 0.27.x still builds once.
- Read the [changelog](https://github.com/madcoda9000/KeePort/blob/main/CHANGELOG.md) and make a backup before every update (**Settings → Backups → Back up now**).
- *Since 0.33.1:* own additions to `docker-compose.yml` (e.g. an extra network) go into `docker-compose.override.yml`; the update script keeps that file and warns before it replaces an edited `docker-compose.yml`. See [Own additions to docker-compose.yml](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#own-additions-to-docker-composeyml).
- After an update, the version badge in the sidebar of the web vault and the admin console shows the running version.
- *Since 0.35:* going back to an older version is not possible once a newer one has started on the data — KeePort stops with a clear message instead of running on data it does not know. If an update fails, the update script now also puts the data back as it was before. [Versions and going back](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#versions-and-going-back) also lists what stays compatible from 1.0 on.

## Backups

- [Backup and restore](Backup-and-Restore) – *since 0.33* KeePort backs itself up every day and restores everything or a selection with a wizard. Set `KEEPORT_BACKUP_PASSPHRASE`, `KEEPORT_BACKUP_PATH` and `TZ` in `.env`.
- [Backup & restore in the deployment guide](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-backup--restore) – the setup steps and the manual way without the built-in backup.
- [Move data from the Docker volume to a folder](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#move-data-from-the-docker-volume-to-a-folder) – needed if **Settings → Data storage** in the admin console shows *Docker volume*.

## Configuration

- [Configuration reference](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-configuration-reference) – every `KEEPORT_*` variable in `.env`.
- [Container log](Container-Log) – *since 0.34* one line per event with time, level and area; `KEEPORT_LOG_LEVEL` sets how much KeePort writes.
- [Request limits](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#request-limits) – sign-in and WebDAV rate limits. You change them in the admin console under **Settings** (see [Admin console](Admin-Console#settings)).

## Problems during installation

See [Troubleshooting](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-troubleshooting) in the deployment guide and [FAQ and troubleshooting](FAQ-and-Troubleshooting) in this wiki.
