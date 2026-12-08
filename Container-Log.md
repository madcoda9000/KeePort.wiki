*Since 0.34.* The container log shows what KeePort does: how it started, who signed in, what administrators changed, backups, e-mails and errors. Each event is one line with the time, the level and the area.

## Open the log

| Where | How |
|---|---|
| Terminal (SSH) | `docker compose logs -f keeport` in the KeePort folder (with `sudo` on Synology). `-f` keeps following new lines; leave it out to see the log once. |
| Synology | **Container Manager → Container → keeport → Log**. The search field finds lines, e.g. `setup token` or `LoginFailed`. |
| QNAP | **Container Station → keeport → Logs**. |

## What a line looks like

```text
2026-12-07 09:14:03 INFO  [Auth] LoginSucceeded: by anna, session Web vault, from 192.168.1.23
```

- **Time** in the server's time zone, set with `TZ` in `.env` (e.g. `TZ=Europe/Berlin`).
- **Level:** `INFO` for normal events, `WARN` for failures and for changes to access (deleted users, changed roles, reset two-factor sign-in, restores), `ERROR` for errors, `CRIT` when KeePort cannot start (e.g. *since 0.35* on data of a newer version).
- **Area** in brackets: `Start`, `Setup`, `Auth`, `Account`, `Users`, `Vault`, `WebDAV`, `Settings`, `Shares`, `Backup`, `E-mail`, `Update` and others.

## What it contains

**At the start**, a summary:

```text
2026-12-07 09:13:58 INFO  [Start] KeePort 0.34.0 starting (time zone Europe/Berlin)
2026-12-07 09:13:58 INFO  [Start] Web vault and WebDAV: http on port 8080
2026-12-07 09:13:58 INFO  [Start] Admin console: https on port 8081 with a stored self-signed certificate (SHA-256 fingerprint AB:CD:…, valid until 2031-12-06). …
2026-12-07 09:13:58 INFO  [Start] Data: /data is the host folder /volume1/docker/keeport-data, 12 accounts, 9 vaults
2026-12-07 09:13:58 INFO  [Start] Backups: daily at 21:00 to /backups, kept 90 days, last successful backup 2026-12-06 21:00
2026-12-07 09:13:58 INFO  [Start] E-mail: smtp.example.com:587 starttls
2026-12-07 09:13:58 INFO  [Start] Trusted proxies: loopback, 172.22.0.1 (gateway)
2026-12-07 09:13:58 INFO  [Start] KeePort is ready.
```

Problems found at the start, such as backups without a passphrase or data in a Docker volume, follow as `WARN` lines.

**While KeePort runs:**

- Everything the [audit log](Admin-Console#audit-log) records — sign-ins, changes by administrators, vault saves, secret links, backups and restores — with the account, the object and the IP address. The audit log in the admin console keeps the details and can be searched and exported.
- Every WebDAV request of a KeePass app.
- Sent and failed e-mails (only the kind of e-mail), warnings to administrators, removed old vault versions and expired secret links, and a new KeePort version.
- `KeePort is stopping.` when the container stops, e.g. for an update or a restore.

**Never in the log:** passwords, app passwords, session cookies, two-factor codes and secrets, vault contents, the SMTP password, the backup passphrase, e-mail addresses and the IDs of secret links. The one exception is the [setup token](First-Steps#step-1-create-the-first-administrator), until the first administrator exists.

## Error IDs

If something goes wrong on the server, the page shows a message such as *"Something went wrong on the server. Error ID 1a2b3c4d is in the container log."* Search the log for the ID — the line and the lines below it name the cause:

```bash
docker compose logs keeport | grep -A 20 1a2b3c4d
```

Include these lines when you report a problem.

## Less or more

`KEEPORT_LOG_LEVEL` in `.env` sets how much KeePort writes:

| Value | Shows |
|---|---|
| `info` (default) | Everything above. |
| `warning` | Only warnings and errors: failed sign-ins, changes to access, problems. |
| `error` | Only errors. |
| `debug` | More details, for troubleshooting. |

Run `docker compose up -d` (with `sudo` on Synology) after changing it.

## fail2ban and other tools

Failed sign-ins have a fixed form:

```text
2026-12-07 09:15:41 WARN  [Auth] LoginFailed: by bob, session Admin console, Wrong password, from 192.168.1.50
```

A fail2ban filter can match them with `failregex = \[Auth\] LoginFailed: .*, from <HOST>$`. Behind a reverse proxy, [trust the proxy](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-trust-your-reverse-proxy) so the line shows the device's address and not the proxy's. KeePort also limits sign-in attempts by itself (**Settings → Request limits**).
