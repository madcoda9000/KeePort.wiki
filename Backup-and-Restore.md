*Since 0.33.* KeePort backs itself up every day: it writes all data into one encrypted file in the backup folder, checks it, deletes old ones and tells administrators when something goes wrong. The restore wizard shows exactly what a restore would add, overwrite or remove before anything changes, and restores everything or only what you choose.

![Backups in the admin console](images/admin-backups.webp)

## Set up backups

Backups need three settings in the `.env` file of your installation. Then run `docker compose up -d` (with `sudo` on Synology) so the container picks them up.

| Setting | Example | Meaning |
|---|---|---|
| `KEEPORT_BACKUP_PATH` | `/volume1/backup/keeport` | The folder for the backup files. Best on another disk or in a shared folder that your NAS backup copies to another device. It must belong to UID/GID 1000 (`sudo chown -R 1000:1000 <folder>`). Without it, backups go to the Docker volume `keeport-backups`. |
| `KEEPORT_BACKUP_PASSPHRASE` | `'a long passphrase only you know'` | Encrypts the backups. At least 16 characters; put it in single quotes if it contains `$` or `#`. Instead, `KEEPORT_BACKUP_PASSPHRASE_FILE` can name a file with the passphrase, e.g. a Docker secret. |
| `TZ` | `Europe/Berlin` | The server's time zone. The daily backup runs at its time in this zone, also across the change to summer time. Default: UTC. |

> **Keep the passphrase outside KeePort as well**, in your password manager or on paper. KeePort never stores it; it only reads it from the environment. Without it, no backup can be restored. If you change it later, older backups still need the old passphrase.

Step-by-step instructions for Synology, QNAP and Linux are in the [deployment guide](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-backup--restore).

## The backup page

Open **Admin console → Settings → Backups**.

| Area | What it shows |
|---|---|
| **Backups** | Whether a passphrase is set (with a short **key ID**), the folder and its free space, the last and the next backup. **Back up now** makes a backup right away, e.g. before an update. Problems (no passphrase, folder not writable, last backup failed) are shown in red; hints such as "the backups are on the same disk as the data" in a grey box. |
| **Schedule** | **Daily at**: the time of the daily backup, default 21:00. **Keep backups for (days)**: default 90. Older backups are deleted after the next backup; the newest one always stays. A backup missed while KeePort was off runs a few minutes after the next start. |
| **Backup files** | Every backup with date, size, KeePort version and the result of its last check. **Restore** opens the restore wizard; the **…** menu has **Check now**, **Download** and **Delete**. *Other passphrase* marks backups made with an earlier passphrase. **Upload backup** adds a `.kpbak` file from elsewhere. |
| **History** | Backups and checks, newest first, with who started them, the result and why a run failed. |

### What a backup contains

Everything KeePort keeps in `/data`: accounts, vault files and their earlier versions, permissions, app passwords, settings, secret links, the **audit log**, the **WebDAV log**, the e-mail log, the admin console's certificate and the keys that protect the SMTP password and authenticator secrets. KeePort makes the backup while it keeps running; saves wait a moment while the vault files are copied, they do not fail. *Since 0.35.3* the unencrypted working copy is made inside the data folder and removed right after; only the encrypted file goes to the backup folder.

The file `keeport-backup-<date>-<time>-v<version>.kpbak` is compressed and encrypted with AES-256-GCM. Its readable part names only the date, the KeePort version and the key ID of the passphrase — no users, vaults or paths.

### Checks and notices

- Right after writing, KeePort reads the whole file back and compares every file in it. Once a week it checks the newest backup again; **Check now** does it on demand.
- Administrators with a confirmed e-mail address get an e-mail when a backup or check fails, and when there was no successful backup for two days. The second warning can be turned off under [Settings → E-mail](Admin-Console#e-mail). There is no e-mail when a backup works.
- The [dashboard](Admin-Console#dashboard) shows the last and next backup; problems appear under **Needs attention**.
- Every backup, check, download, deletion and restore is in the [audit log](Admin-Console#audit-log), area **Backups**.

## Restore

Click **Restore** next to a backup, or **Upload backup** first for a file from elsewhere. If the backup was made with another passphrase, KeePort asks for it. KeePort then decrypts and checks the backup and shows **What would change** — nothing has been changed at this point.

*Since 0.35.3*, KeePort refuses a backup whose contents it would never write itself (for example file names outside the vault folder or foreign key files), that is unusually large or expensive to open, or that does not fit on the data volume with 512 MiB to spare. The message says why.

![Restore wizard with the comparison](images/admin-restore.webp)

| Part | What it shows |
|---|---|
| **Accounts** | Each account with its state: **Added** (only in the backup), **Differs** (with what differs: role, e-mail, account password, two-factor sign-in, passkeys, app passwords, permissions), **Unchanged**, or **Removed** (only now). Your own account is **Kept (signed in)**. |
| **Vaults** | Revision, last change and size now and in the backup. **Newer now** marks a vault that was changed after the backup; restoring it replaces those changes. |
| **Settings** | The settings that differ, with the current value and the one in the backup. Secrets such as the SMTP password show only that they changed. |
| **Secret links** | How many links are only in the backup, in both, or only now. |
| **Logs** | The number of entries and the time range of the audit log, the WebDAV log and the e-mail log, now and in the backup. |

**Export CSV** saves the comparison, for example for your records.

### Complete restore or a selection

- **Complete restore**: afterwards everything is as in the backup. Accounts, vaults and links that exist only now are removed.
- **Choose what to restore**: tick single accounts and vaults, **Restore settings**, **Restore missing links**, and choose per log **Keep current**, **Merge** (add the backup's missing entries) or **Replace**. Nothing is removed.
  - A vault can be **overwritten**: the backup's content becomes a new revision, so KeePass apps reload it, and the current state stays available under [Vault versions](Admin-Console#vault-versions). Or it is **added as a copy** under a new name, e.g. `family (backup 2026-12-06).kdbx`.
  - A restored account gets its password, e-mail, two-factor sign-in, passkeys, app passwords and permissions from the backup and is signed out.

Your own account is never overwritten. If the backup has an account with the same name, it is not restored; its vault permissions and app passwords go to your account.

### Starting the restore

Click **Restore completely** or **Restore selection**, enter your account password and type the confirmation word (**RESTORE**, in German **WIEDERHERSTELLEN**). KeePort then:

1. backs up the current state (shown as *Before a restore* in the history),
2. restarts and applies the restore before it serves anything again — the page waits and says when KeePort is back, usually within a minute,
3. signs out everyone except you and sends an e-mail to the administrators.

KeePass apps keep working with their app passwords. After a complete restore, the previous state stays in the data folder as `.before-restore-<time>` for 7 days. If applying fails, KeePort keeps the previous state; the reason is in the container log, the audit log and the e-mail. *Since 0.35.3*, if KeePort stops while it swaps the data (power cut, killed container), the next start puts the previous state back and says so in the container log; start the restore again.

> The restart relies on `restart: unless-stopped` in `docker-compose.yml`. If you run KeePort without a restart policy, start the container yourself after the restore.

## Moving to a new server or starting over

1. Install KeePort as described in [Installation and updates](Installation-and-Updates), with the backup folder in `KEEPORT_BACKUP_PATH` and the same `KEEPORT_BACKUP_PASSPHRASE` (or enter the passphrase in the wizard later).
2. Create the administrator with the setup token, as in [First steps](First-Steps).
3. The dashboard of a KeePort without vaults offers **Restore from a backup**. Choose the backup or upload it, check the comparison and choose **Complete restore**.

A backup can only be restored by a KeePort of the same or a newer version. If it was made with a newer version, update KeePort first.

## Questions

**Do I still need my NAS backup?** Yes — KeePort's backups are on the same server. Copy the backup folder to another device or the cloud with Hyper Backup, Hybrid Backup Sync, restic or similar. KeePort does not need to be stopped for that.

**Can an administrator read the vaults in a backup?** No. Vaults stay encrypted with their master passwords inside the backup, as on the server.

**I lost the passphrase.** Set a new one in `.env`; new backups use it. Backups made with the lost passphrase cannot be opened.
