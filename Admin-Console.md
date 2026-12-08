The admin console is where administrators manage KeePort: vault files, users, permissions, WebDAV app passwords, rate limits and logs. It never shows the contents of a vault. This page describes every page of the console. For the first setup, see [First steps](First-Steps).

## Reaching the admin console

- Address: **`https://<host>:8081/admin`**. Use `https://`; plain `http://` to the admin port does not work.
- The admin console only answers on the admin port. On the web vault port (`8080`) `/admin` returns `404`.
- The port uses HTTPS with a self-signed certificate that KeePort creates on first start. Your browser warns once; accept it. See [the admin certificate warning](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#the-admin-certificate-warning).
- By default the admin port is reachable from every network of the host. Never forward it on your router or publish it through a reverse proxy. On a server with a public IP, set `KEEPORT_ADMIN_BIND=127.0.0.1` and use an SSH tunnel. See [Who can reach the admin console?](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#who-can-reach-the-admin-console)
- Only accounts with the role **Admin** can sign in. Admin accounts cannot use the web vault or WebDAV.

## Layout

- The sidebar lists **Dashboard**, **Vault files**, **Users**, **WebDAV credentials**, **Settings** and **Logs** (with **Audit log**, **WebDAV logs** and *since 0.23* **E-mail log** below it).
- The sidebar header shows the running KeePort version.
- The sidebar footer shows your account and the **Profile** button.
- The top bar has a light/dark mode button and **Sign out**.
- Tables have a search field, sortable column headers and paging with 10, 20 or 50 rows per page.
- *Since 0.25:* keyboard shortcuts – **?** shows them, **/** jumps to the search, **G** then **U** opens Users and so on. See [Keyboard shortcuts](Keyboard-Shortcuts#admin-console).

If KeePort's data is stored in a Docker volume or not mounted at all, every page shows the warning **Your data may not be backed up**, with a link to the storage details and to the guide for moving the data to a folder.

## Update notice

*Since 0.29.* When a new KeePort version is out, the admin console says so after you sign in: on a computer in a window, on a phone as a card at the top of the page.

![Notice about a new KeePort version](images/admin-update-notice.webp)

- It shows the new and the installed version, when the new one was released and how many versions you are behind.
- Releases with security fixes are marked in red with **Security fixes**. Install them soon.
- **How to update** shows the command for the update script on a Synology or QNAP NAS (`sudo bash keeport/scripts/keeport-update.sh`) with a copy button, and **All ways to update** opens the update section of the deployment guide.
- **What's new** opens the release page of the newest version on GitHub in a new tab.
- **Remind me in 7 days** (or Esc, or the X) hides the notice in this browser for seven days. If an even newer version comes out in the meantime, the notice shows again right away.
- While an update is available, a dot on the version badge at the top of the sidebar says so, also after you put the notice off. The [Dashboard](#dashboard) shows the newest version, and administrators with a confirmed address get [one e-mail per version](#e-mail).

KeePort checks GitHub's release list two minutes after the start and then every 12 hours. You turn it off under [Settings → Updates](#updates).

## Dashboard

*Since 0.10.*

The console opens on the dashboard. It shows the state of your KeePort instance at a glance. Click **Refresh** to reload it.

![Admin dashboard](images/admin-dashboard.webp)

| Area | What it shows |
|---|---|
| Status badge | **KeePort is running**, or **Status not available** if the dashboard could not be loaded. |
| **Uptime** | How long KeePort has been running and since when. |
| **Vaults** | Number of vaults, deleted vaults and conflict copies. The arrow opens **Vault files**. |
| **Accounts** | Number of users and admins, including disabled ones. The arrow opens **Users**. |
| **WebDAV app passwords** | Active app passwords and WebDAV requests in the last 24 hours. |
| **Sign-ins** | Successful / failed sign-ins to the admin console and the web vault in the last 24 hours and 7 days. Rate-limited requests are not counted. |
| **WebDAV activity** | Requests, errors, **Outdated saves (412)** and the last request in the last 24 hours. **Logs** opens the WebDAV logs. |
| **System** | KeePort version, .NET, operating system, whether it runs in Docker, start time. |
| **Network & admin access** | Container IPs, vault and admin ports, whether admin HTTPS is on, certificate expiry and SHA-256 fingerprint, trusted proxies. |
| **Data storage** | Whether data is in a host folder or a Docker volume, the data directory and its source on the host. |
| **Backups** (*since 0.33*) | The last and next backup, whether a passphrase is set, and the backup folder. The arrow opens [Backups](Backup-and-Restore). |

A **Needs attention** box appears when something needs a look:

- Data is not stored in a host folder and may be missing from NAS backups.
- Conflict copies wait for review.
- The admin certificate expires within 30 days. KeePort renews it on the next restart.
- Failed admin sign-ins in the last 24 hours.
- Backups do not work: no passphrase, folder not writable, last backup failed, or no successful backup for two days (*since 0.33*).

On a KeePort without vaults and other accounts, the dashboard offers **Restore from a backup** (*since 0.33*), see [Backup and restore](Backup-and-Restore#moving-to-a-new-server-or-starting-over).

KeePort only counts sign-ins per hour. It stores no names, IP addresses or passwords for this and keeps the counts for 30 days. Values that could not be read show **Not available**, never zero. Docker's own status is not visible from inside the container; use an external monitor to know when the whole container is down.

## Vault files

Here you create, upload, rename, download, delete and restore vault files, and open their permissions.

![Vault files page](images/admin-vaults.webp)

### Create a vault

The vault is created and encrypted in your browser, then uploaded. This needs a secure connection (HTTPS or `localhost`). Over plain HTTP the card shows **Secure connection required** and the button is disabled.

1. In **Create a vault**, enter a **Vault name**, for example `family.kdbx`.
2. Enter a **Master password**.
3. Click **Create KDBX**.

KeePort never receives the master password. Keep it safe; it cannot be recovered.

### Upload a vault

1. In **Upload a vault**, click the **KDBX file** field.
2. Select a `.kdbx` file. It uploads as soon as you select it.

Rules for uploads:

- The name must end in `.kdbx` and must not already be used by another vault.
- The file must be a real KDBX file. Other files are rejected.
- An upload always creates a new vault. You cannot replace the contents of an existing vault by uploading a file with the same name.

### The vault list

**Stored vaults** lists every vault with **Name**, **Size**, **Rev** (revision), **Updated**, **Status** and **Actions**.

- **Rev** counts the saves. Each accepted save increases it by one.
- KeePort keeps only the current file of each vault. There are no older file revisions on the server to roll back to. Earlier versions of single entries are stored inside the vault itself (see [History and tags](History-and-Tags)). For file-level copies, use backups.

### Rename a vault

1. Click **Rename** in the vault's row.
2. Enter the new **File name** (ending in `.kdbx`).
3. Click **Save name**.

Renaming does not change the encrypted contents. KeePass apps that use the old WebDAV address must be pointed to the new name. Vaults cannot be renamed via WebDAV.

### Download a vault

Click the download button in the vault's row. You get the encrypted `.kdbx` file, which any KeePass app can open with the master password. This also works for deleted vaults.

### Vault versions

*Since 0.18.*

Every save keeps the previous state of the vault file on the server: saves from the web vault, from KeePass apps over WebDAV, and restores. Click **Versions** in the vault's row to see them.

![Vault versions](images/admin-vault-versions.webp)

| Column | Meaning |
|---|---|
| **Revision** | The revision number. The first row is the **Current** one. |
| **Saved** | How long ago; hover for the exact time. |
| **By** | The account that saved it. |
| **Via** | How it was saved: *Web vault*, *WebDAV · <app password>*, *Upload* or *Restore of revision n*. Versions saved before 0.18 show *Unknown*. |
| **Size** | The size of the encrypted file. |

- The download button saves that version as `<name>-r<revision>.kdbx`. Open it in any KeePass app with the master password that was valid at that time — for example to copy a single entry back.
- **Restore** saves the version's content as a **new revision**. KeePass apps see the change and load it on their next sync; users who have the vault open in the web vault click **Reload**. The state before the restore stays in the list, so a restore can be undone. Restores are logged as `VaultVersionRestored`.

How many versions are kept is set under [Settings → Vault versions](#vault-versions-retention). If the server cannot keep the previous state (for example because the disk is full), it refuses the save and leaves the vault unchanged; the app reports an error and can try again later.

### Delete and restore a vault

Deleting is a soft delete. The file stays on the server and can be restored.

To delete a vault:

1. Click **Delete** in the vault's row.
2. Confirm **Move this vault to deleted files?** with **Delete**.

A deleted vault disappears from the web vault and from WebDAV.

To restore a vault:

1. Select **Show deleted** above the list.
2. Click **Restore** in the row of the deleted vault.

A restored vault gets back its permissions: deleting a vault keeps them. If another vault now uses the same name, the restore is refused; rename that vault first.

There is no permanent delete in the admin console. Vaults cannot be deleted via WebDAV.

### Conflict copies

KeePort never silently overwrites a vault. Every save is checked against the version the client last saw. If someone else saved in between, the original stays untouched and the submitted file is stored as a separate vault, a conflict copy, named like:

```text
<name>.conflict-<UTC timestamp>-<client>-<id>.kdbx
```

`<client>` is `webdav` for KeePass apps and `rest` for the web vault.

- Conflict copies appear in **Stored vaults** like any other vault.
- They have no access grants, so only administrators see them.
- The dashboard counts them and lists them under **Needs attention**.

*Since 0.35.2*, a vault keeps at most **10** conflict copies. Further outdated saves are refused without a copy, and the person gets a message to reload the vault. Delete conflict copies you no longer need. A vault from the recycle bin is only restored when no other active vault has its name — rename one of them first.

What you can do with a conflict copy:

- **Download** it and give it to the person who made the change, or merge it in a KeePass app.
- Click **Permissions** to share it with the person, so they can open it in the web vault and copy their changes over.
- **Delete** it when it is no longer needed.

### Permissions

Each vault has its own access list. A new vault has none.

To change who can access a vault:

1. Click **Permissions** in the vault's row. The **Vault permissions** panel opens.
2. For each user, choose **No access**, **Read only** or **Read and write**.
3. Click **Save permissions**.

![Vault permissions panel](images/admin-permissions.webp)

| Permission | Web vault | WebDAV (KeePass apps) |
|---|---|---|
| **No access** | The vault is not listed. | The vault is not listed; access is refused. |
| **Read only** | The vault opens with a **Read-only** badge. Changes cannot be saved. | The app can download the vault. Saves are refused with `403`. |
| **Read and write** | The vault opens with a **Read-write** badge. Changes are saved to the server. | The app can download and save the vault. |

Good to know:

- The panel lists only enabled accounts with the role **User**. Admin accounts and disabled accounts are not shown.
- **Save permissions** replaces the whole access list of the vault.
- Permissions are checked the same way in the web vault, the API and WebDAV.

## Users

Here you create accounts, change roles, disable accounts, reset passwords and delete accounts.

![Users page](images/admin-users.webp)

### Roles

| Role | Can use |
|---|---|
| **Admin** | Only the admin console. |
| **User** | Only the web vault and WebDAV, for the vaults they were granted. |

If one person needs both, create two accounts.

### Create a user

1. In **Create a user**, enter **Username**, **Email address** and **Password**.
2. Choose the **Role**: **User** or **Admin**.
3. Click **Create user**.

Rules:

- Username: 3 to 64 characters; letters, digits, `.`, `_`, `-` and `@`. Each username can exist only once.
- Password: 10 to 256 characters, not the same as the username.
- A valid email address is required.

A new user has no vault access. Grant it under [Permissions](#permissions).

*Since 0.19:* if [e-mail](#e-mail) is set up, you can tick **Send an invitation by e-mail instead of setting a password** for a user account. KeePort e-mails a link (valid for 48 hours) with which the person chooses their own password; you never know it. **Send invitation** in the user's **⋯** menu sends a new link, for example when the first one expired. The user list shows next to each address whether it is confirmed.

### Edit an account

The **Accounts** table shows **User** (with email and whether it is confirmed), **Role**, **Status** (*Active* or *Disabled*), **2FA** and **Last login**. *Since 0.21.1* every action is in the **⋯** menu at the end of the row, so the table fits without scrolling sideways. To change an account:

1. Click **⋯** → **Edit…**.
2. Change the **Role**, tick **Disable account**, or type a **New password** (leave it empty to keep the password).
3. Click **Save**.

- **Disabled** accounts cannot sign in. Their open sessions stop working, and their WebDAV app passwords are refused.
- A **New password** replaces the account password. Use this when a user forgot their password. It does not change any vault master password.
- A new password signs the account out everywhere: open sessions in the web vault end at once. *Since 0.14.2.* WebDAV app passwords are separate and keep working; revoke them under [WebDAV credentials](#webdav-credentials) if a device was lost. If you reset your own password, you stay signed in in the current browser.
- The last enabled administrator cannot be disabled or changed to **User**.
- *Since 0.21.2:* you cannot disable your own account or change your own role; ask another administrator.

### Two-factor sign-in of an account

*Since 0.20.* The **2FA** column shows **On** for accounts that sign in with a second factor. If a user lost their phone and recovery codes, click **⋯** → **Reset 2FA** and confirm: the passkeys (*since 0.21*), the authenticator app, codes by e-mail and recovery codes of the account are removed or turned off, and it is signed out everywhere. The user signs in with the password alone and can set up a second factor again. The user gets an e-mail about the reset.

![Users with the 2FA column](images/admin-users.webp)

### Delete an account

1. Click **⋯** → **Delete** in the row.
2. Confirm with **Delete**.

This permanently removes the account, its vault permissions, its WebDAV credentials and its sessions. The vault files stay. You cannot delete your own account or the last administrator.

## WebDAV credentials

KeePass apps sign in with a WebDAV app password, not with the account password. Create one per device, so you can revoke a lost phone without affecting the others.

![WebDAV credentials page](images/admin-webdav-credentials.webp)

### Create an app password

1. In **Create a WebDAV credential**, choose the **User**. Only enabled accounts with the role **User** are offered.
2. Enter a **Label** for the device, for example `iPhone KeePassium` (up to 100 characters).
3. Enter an **App password**: 10 to 256 characters, not the same as the username.
4. Click **Create credential**.
5. Note the **Username** of the new row in **App credentials**.

KeePort generates the WebDAV username from the account name and the label, for example `anna-iphone-keepassium` for the user `anna` and the label `iPhone KeePassium`. If the name is taken, it adds a number.

Give the user the generated WebDAV username and the app password. The app password is stored only as a hash and is not shown again. If it gets lost, revoke the credential and create a new one.

### The credential list

**App credentials** shows **Username**, **Label**, **User**, **Created**, **Last used**, **Status** and **Actions**.

### Revoke an app password

1. Click **Revoke** in the row.
2. Confirm **Revoke WebDAV access?** with **Revoke**.

The app that uses this credential can no longer connect. The row stays in the list with the status **Revoked**. Revoking does not affect the user's web vault sign-in or their other app passwords.

## Settings

Server-wide settings. *Since 0.26.1* the page has a menu on the left with the areas **E-mail**, **Two-factor sign-in**, **Sharing secrets**, **Rate limits**, **Vault versions**, **Updates** (*since 0.29*), **Audit log**, **Backups** (*since 0.33*, see [Backup and restore](Backup-and-Restore)) and **Data storage**; only the chosen area is shown on the right. On narrow screens the menu is a row above the area. The page remembers the last area while you stay signed in; the warning about the data storage opens **Data storage** directly.

![Settings page](images/admin-settings.webp)

### E-mail

*Since 0.19.* Optional. With e-mail set up, KeePort sends invitations, password reset links, codes to confirm addresses, security notifications to users and warnings to administrators — each in the recipient's language.

| Field | Meaning |
|---|---|
| **SMTP server**, **Port**, **Security** | e.g. `smtp.example.com`, `587` with STARTTLS or `465` with SSL/TLS. *None* only for a relay in your own network. |
| **Username**, **Password** | If the server needs a sign-in. The password is stored encrypted and never shown again; leave the field empty to keep it. *Since 0.35.2*, it must be entered again when you change the server, port, security or username, so the stored password never goes to another server. |
| **Sender address**, **Sender name** | Who the e-mails come from. |
| **Web vault address** | Links in e-mails point here, e.g. `https://vault.example.com`. Never the admin console. |

**Admin warnings** go to every active administrator whose address is confirmed (see [Admin profile](#admin-profile)):

| Warning | When | At most |
|---|---|---|
| Many failed sign-ins | 10 within 15 minutes | hourly |
| Admin certificate expires | within 30 days | weekly |
| Data not in a host folder | Docker volume or not mounted | weekly |
| Low disk space | under 1 GB or 5 % free | daily |
| No successful backup for two days (*since 0.33*) | backups are set up, but none worked for two days | daily |
| New KeePort version (*since 0.29*) | a new release is out; the subject says when it includes security fixes | once per version |

**Send test e-mail** sends a message to your own address right away and shows the mail server's answer if it fails. Below, the card shows how many e-mails are waiting, sent and failed in the last 7 days, and the last error. Failed e-mails are retried after 1, 5, 15 and 60 minutes. Each e-mail is listed in the [E-mail log](#e-mail-log).

*Since 0.23:* **Keep e-mail log (days)** sets how long sent and given-up e-mails stay in the E-mail log: 1 to 365 days, by default 30.

### Two-factor sign-in

*Since 0.20.* Rules for [two-factor sign-in](Account-Settings#two-factor-sign-in):

- **Required:** *Administrators must set up two-factor sign-in* and/or *Users must set up two-factor sign-in* (both off by default). Accounts without a second factor see only the setup after signing in.
- **Codes by e-mail:** whether administrators (off by default) and users (on by default) may use codes by e-mail. When you turn it off, e-mail codes stop counting as second factor for those accounts.

![Two-factor rules](images/admin-2fa-settings.webp)

If you are the only administrator and lost both your phone and your recovery codes, run `keeport-admin reset-mfa <username>` in the container, see [FAQ](FAQ-and-Troubleshooting#i-lost-my-phone-with-the-authenticator-app).

### Sharing secrets

*Since 0.26.* Rules for [sharing secrets](Sharing-Secrets) with people without an account. Administrators see only metadata; they cannot read shared secrets.

| Setting | Meaning |
|---|---|
| **Who may share** | **Nobody (off)** (default), **All users**, or **Only users marked as allowed**. |
| **Longest validity (days)** | 1 to 30, default 7. |
| **Most views per link** | 1 to 20, default 5. |
| **Always require a password for the recipient** | Every link needs a password. |
| **KeePort may e-mail the link to the recipient** | The user can let KeePort send the link. A recipient password is then required, because the server sees the key while it sends the e-mail. Needs e-mail to be set up. |
| **Recipients may be asked to confirm their e-mail address with a code** | The user can require a code that KeePort sends to the recipient. Needs e-mail to be set up. |

Below the rules:

- **Users:** for each user **Default** (follows the rule), **Allowed** or **Blocked**. **May share** shows the result.
- **Vaults:** untick a vault to forbid sharing its entries, for example a team vault. Existing links from that vault stop working.
- **Shares:** all links with label, owner, vault, validity, views and status. **Revoke** deletes the secret at once.

Sharing always needs read-write access to the vault. The audit log records sharing in the category **Sharing**.

![Sharing settings](images/admin-sharing.webp)

### Rate limits

Limits are counted in requests per minute per IP address. Changes take effect immediately and survive restarts.

| Field | Applies to | Default |
|---|---|---|
| **Sign-in and setup** | Sign-in to the admin console and the web vault, and the first-run setup | 10 |
| **WebDAV** | All WebDAV requests, including failed authentication attempts | 60 |

To change them:

1. Enter whole numbers of 1 or more.
2. Click **Save rate limits**.

A client that goes over a limit gets `429 Too Many Requests` and has to wait. *Since 0.30*, the sign-in pages show such a client a card with a countdown instead of an error line; in the admin console it also points to trusting the reverse proxy and to this setting. Behind a reverse proxy, [trust the proxy](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-trust-your-reverse-proxy) first; otherwise all devices share one quota.

### Vault versions retention

*Since 0.18.*

The **Vault versions** card sets how many [earlier versions](#vault-versions) are kept:

| Field | Meaning | Default |
|---|---|---|
| **Versions per vault** | The newest versions are kept. `0` turns versions off and deletes the kept ones. | 30 |
| **Keep versions for (days)** | Older versions are removed once a day. `0` keeps them regardless of age. | 90 |

The card also shows how much space the kept versions use. Versions are stored in `/data/vault-versions`, so a backup of the data folder includes them. Changes are logged as `VersionSettingsChanged`.

### Updates

*Since 0.29.* Controls the [update notice](#update-notice).

![Settings area Updates](images/admin-update-settings.webp)

| Setting | Meaning |
|---|---|
| **Look for new KeePort versions** | On by default. KeePort reads its release list from `api.github.com` two minutes after the start and then every 12 hours. GitHub sees the server's IP address, but not the version, users or vaults. Off: no notice, no e-mail, no request to GitHub. |
| **Show the notice in the web vault too** | On by default. Web vault users then see a short hint that a new version is out. They cannot install it themselves. |

Above the switches, the area shows the result of the last check (up to date, or which version is available with a link to its release page), when it ran, and the error if the last check failed. **Check now** asks GitHub right away, at most once a minute.

If the server sets `KEEPORT_UPDATE_CHECK=false`, the check is off for good and the area says so.

### Audit log retention

*Since 0.16.*

The **Audit log** card sets how many days the [audit log](#audit-log) keeps its entries: 1 to 3650 days, default 365. Whatever the setting, at most the newest 50,000 entries are kept. A shorter value deletes older entries as soon as you click **Save retention**. The change itself is logged as `AuditRetentionChanged`.

### Data storage

*Since 0.6.*

The **Data storage** card shows where KeePort keeps its database, vault files and admin certificate.

| Value | Meaning |
|---|---|
| **Host folder** | Data is in a folder on the host (set via `KEEPORT_DATA`). Include this folder in your backups. |
| **Docker volume** | Data is in a Docker volume. NAS backup tools such as Hyper Backup or Hybrid Backup Sync do not include it. |
| **Not mounted** | Data is inside the container only and is lost when the container is recreated. |
| **Unknown** | KeePort is not running in Docker, or the mount table is unavailable. |

**Inside the container** shows the data path in the container, **On the host** the source on the host. On Synology the host path is shown as DSM sees it, for example `/@syno/docker/keeport-data` for `/volume1/docker/keeport-data`.

If the card shows **Docker volume** or **Not mounted**, follow [Move data from the Docker volume to a folder](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#move-data-from-the-docker-volume-to-a-folder).

### Admin profile

Your own admin account is managed from the sidebar, not from **Settings**.

1. Click **Profile** in the sidebar footer. The **Account settings** window opens, with the areas **Account** (email, language), **Password**, **Two-factor sign-in** (passkeys, authenticator app; *since 0.21*) and **Notifications** (*since 0.20.1*). Passkeys need the admin console under a domain name with a valid certificate; on `https://<IP>:8081` the profile explains why they are missing.
2. To change your email, edit **Email address** and click **Save email**.
3. To change your password, enter **Current password**, **New password** and **Confirm new password**, then click **Change password**.
- To get [admin warnings](#e-mail), confirm your address: **Send code**, enter the code from the e-mail, **Confirm** (*since 0.19*). You can also choose to be told about sign-ins from a new browser.
- To protect your admin account with an authenticator app, use **Two-factor sign-in** (*since 0.20*), as described in [Account settings](Account-Settings#two-factor-sign-in).
4. To change the language of the admin console, pick it under **Language** (*since 0.17*). It is saved right away and works as described in [Account settings → Language](Account-Settings#language).

## Audit log

*Since 0.16.*

Open **Logs → Audit log** (clicking **Logs** opens it directly). The page shows who signed in and who changed users, vaults, permissions, WebDAV app passwords and settings, and when. Passwords, tokens and vault contents are never logged. *Since 0.34* every entry also appears as one line in the [container log](Container-Log).

![Audit log page](images/admin-audit-log.webp)

**Counts.** Four tiles at the top show all retained entries, the entries of the last 24 hours and the last 7 days, and the failed sign-ins of the last 24 hours. If there are failed sign-ins, **Show** lists them.

**Filters.** Narrow the list by **User** (part of the name), **Action**, **Area**, a date range (**From**, **To**, whole days), **Search** (target, details, IP address) and **Only failed actions**, then click **Search**. **Reset** clears all filters.

**Action tags.** Every entry has an action tag, shown as a badge. Failed actions are red, the others have the colour of their area. Click a badge to show only entries with that tag.

| Area | Action tags |
|---|---|
| Sign-in | `LoginSucceeded`, `LoginFailed`, `Logout`, `SetupCompleted`, `SetupFailed` (*since 0.34*: a wrong setup token), `InvitationAccepted`, `PasswordResetRequested`, `PasswordResetCompleted` |
| Own account | `PasswordChanged`, `EmailChanged`, `SettingsChanged`, `EmailVerified` |
| Users | `UserCreated`, `UserRoleChanged`, `UserDisabled`, `UserEnabled`, `UserPasswordReset`, `UserDeleted`, `InvitationSent` |
| Vaults | `VaultUploaded`, `VaultRenamed`, `VaultDeleted`, `VaultRestored`, `VaultPermissionsChanged`, `VaultSaved`, `VaultConflictCopy`, `VaultDownloaded`, `VaultVersionRestored` |
| WebDAV | `AppPasswordCreated`, `AppPasswordRevoked` |
| Settings | `RateLimitsChanged`, `AuditRetentionChanged`, `VersionSettingsChanged`, `EmailSettingsChanged`, `TestEmailSent` |
| Backups (*since 0.33*) | `BackupCreated`, `BackupFailed`, `BackupVerified`, `BackupDeleted`, `BackupDownloaded`, `BackupUploaded`, `BackupSettingsChanged`, `RestorePreviewed`, `RestoreStarted`, `RestoreCompleted`, `RestoreFailed`. Scheduled runs show *System* as the user. |

| Column | Meaning |
|---|---|
| **Time** | When it happened, with seconds. |
| **User** | Who did it. At a failed sign-in with a name that does not exist, the typed name is shown with *(unknown)*. |
| **Action** | The action tag. |
| **Target** | The user, vault, app password or setting acted on; for sign-ins *Web vault* or *Admin console*. |
| **Details** | For example `anna: none → read-write`, `Web vault · revision 12`, `WebDAV · Pixel 8 · revision 13`, `Wrong password`, `365 → 180 days`. Hover to see long text in full. |
| **IP address** | The device's address. Hover to see the browser or app. |

Some details worth knowing:

- `VaultSaved` appears once for every saved revision, whether it came from the web vault or a KeePass app. `VaultConflictCopy` (red) means a save arrived for an older version and was kept as a [conflict copy](#conflict-copies).
- A failed sign-in names the reason: *Unknown username*, *Wrong password*, *Account disabled*, *Administrator account* (an admin tried the web vault) or *Not an administrator account*.
- **Export CSV** downloads all entries that match the current filters. Times are in UTC.

The list is paged on the server; choose 25, 50 or 100 rows per page. How long entries are kept is set under [Settings → Audit log retention](#audit-log-retention).

## WebDAV logs

Open **Logs → WebDAV logs**. The page shows the latest 5,000 WebDAV requests from KeePass apps. Use it when an app cannot sync or save. Passwords and file contents are never logged.

![WebDAV logs page](images/admin-webdav-logs.webp)

| Column | Meaning |
|---|---|
| **Time** | When the request arrived, with seconds. |
| **Method** | For example `PROPFIND`, `GET`, `PUT`, `MOVE`. |
| **Path** | The requested path below `/webdav`. |
| **Status** | The answer. `401` is shown neutral, because every app gets it once before it sends its credentials. Other errors are highlighted. |
| **Credential** | The WebDAV username, or empty if the request was not authenticated. |
| **Client IP** | The device's address. If all devices show the same address, trust your reverse proxy. |
| **Details** | `If-Match`, `Depth`, the move destination, `Overwrite` and the request size, if present. |
| **Duration** | Processing time in milliseconds. |

Click **Refresh** to load new requests.

Common status codes when an app saves:

| Status | Meaning |
|---|---|
| `412` | The vault changed on the server since the app downloaded it. The submitted file was kept as a conflict copy. |
| `428` | The app neither sent `If-Match` nor downloaded the vault with this app password first. Reopen the vault in the app and save again. |
| `403` | The user has read-only access, or the app tried to delete or rename a vault. |
| `404` on a temporary name | The app uses a naming pattern for temporary files that KeePort does not know. |
| `429` | The WebDAV rate limit was hit. |

More in [KeePass apps](KeePass-Apps) and [FAQ and troubleshooting](FAQ-and-Troubleshooting).

## E-mail log

*Since 0.23.* Open **Logs → E-mail log**. The page lists every e-mail KeePort sent or tried to send, newest first, for as long as set in [Settings → E-mail](#e-mail) (30 days by default). Use it when someone says an e-mail did not arrive. The content of the e-mails — codes and links — is deleted as soon as an e-mail was sent and is never shown.

![E-mail log page](images/admin-email-log.webp)

| Column | Meaning |
|---|---|
| **Time** | When the e-mail was queued, with seconds. |
| **Type** | For example *Invitation*, *Password reset*, *Sign-in code*, *New sign-in* or *Test e-mail*. |
| **Recipient** | The address the e-mail went to. |
| **Subject** | The subject line in the recipient's language. |
| **Status** | *Waiting* (in the queue), *Retrying* (failed, KeePort tries again after 1, 5, 15 and 60 minutes), *Sent* (the mail server accepted it) or *Given up* (failed after the last try). Hover *Waiting* or *Retrying* to see the next try. |
| **Attempts** | How many tries failed. |
| **Error** | The mail server's last answer, e.g. `Connection refused` or an authentication error. |

The **Status** filter shows only e-mails in one state; the search covers all columns. Click **Refresh** to load new entries.

*Sent* means the mail server accepted the e-mail. If it still does not arrive, look in the spam folder and check that it went to the right address. If an expected e-mail is missing from the log, it was not due: security notifications go only to confirmed addresses, and sign-in notices only for a new browser or device.
