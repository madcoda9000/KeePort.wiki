KeePort works with the KeePass apps you already use. Mobile apps connect via WebDAV with an app password and sync the same `.kdbx` files you open in the [web vault](Web-Vault). Desktop KeePassXC works with the files directly. This page explains how to connect each app and what happens when two devices save at the same time.

## What you need

Your administrator gives you three things:

| Setting | Value |
|---|---|
| Server / URL | `https://vault.example.com/webdav` (in the LAN also `http://<nas-ip>:<port>/webdav`) |
| Username | The generated **WebDAV username**, for example `anna-iphone-keepassium`. It is not your account name. |
| Password | The **WebDAV app password** for this device. It is neither your account password nor the vault master password. |

The administrator creates the app password under **WebDAV credentials** in the admin console (see [Admin console](Admin-Console#webdav-credentials)). Use one app password per device.

The vault itself is still protected by its master password (and key file, if any). The app asks for it when you open the vault, and it never leaves the device.

## WebDAV addresses

- `/webdav` lists every vault you can read. Vaults you have no access to are not shown.
- Each vault is at `/webdav/<file name>`, for example `https://vault.example.com/webdav/family.kdbx`.
- There are no subfolders.

If your app asks for a folder, use `/webdav`. If it asks for a file, use the full address of the vault.

Use HTTPS as soon as the app connects from outside your LAN.

## Supported apps

| App | Platform | Connection | Status |
|---|---|---|---|
| KeePass2Android | Android | WebDAV | Save, sync and merge verified on a device |
| KeePassium | iOS / iPadOS | WebDAV | Edit and sync verified on a device |
| KeePassXC | Desktop | File (download / upload) | KDBX files, TOTP and attachments verified with 2.7.6 |
| KeePassDX | Android | WebDAV through a storage provider such as DAVx⁵ | Expected to work, not yet verified |

## Connect KeePass2Android

1. Open a database from a WebDAV / HTTPS location in KeePass2Android.
2. Enter the vault address, for example `https://vault.example.com/webdav/family.kdbx`.
3. Enter the WebDAV username and the app password.
4. Open the vault with its master password.

KeePass2Android saves in two steps: it uploads to a temporary file and then moves it onto the vault. KeePort supports this. It holds the temporary file for up to 15 minutes (at most 4 per app password) and only replaces the vault when the app moves exactly that file onto it.

## Connect KeePassium

1. Add a vault from a WebDAV server in KeePassium. KeePassium's own [WebDAV guide](https://support.keepassium.com/kb/sync-webdav/) shows the screens.
2. Enter the vault address or `https://vault.example.com/webdav`.
3. Enter the WebDAV username and the app password.
4. Open the vault with its master password.

## Connect KeePassDX

KeePassDX uses Android's file picker. Add KeePort in a provider such as [DAVx⁵ WebDAV Mounts](https://manual.davx5.com/webdav_mounts.html) with the same URL, username and app password, then open the vault from there. This setup is not yet verified.

## KeePassXC

KeePassXC has no WebDAV connection to KeePort. Use it with the files themselves:

- **Open a vault from KeePort:** an administrator downloads the `.kdbx` file under **Vault files** in the admin console. KeePassXC opens it with the master password.
- **Bring a KeePassXC vault into KeePort:** an administrator uploads the file under **Vault files → Upload a vault**. This creates a new vault.

An upload cannot replace an existing vault with the same name. Changes you make in a downloaded copy do not flow back to the server on their own. Keep one place where the vault is edited, or merge the copies in KeePassXC before you upload.

KeePassXC is also a good way to create a vault when the admin console cannot create one (for example without a secure connection).

## How sync and conflicts work

Every vault on the server has a revision and an ETag (a version tag). A save is only accepted if it is based on the version currently on the server.

- Apps that send `If-Match` are checked against that version.
- Apps that do not send it, such as KeePass2Android, are checked against the version their app password **last downloaded**. That is why each device needs its own app password.
- If the app neither sent `If-Match` nor downloaded the vault before, KeePort answers `428 Precondition Required` and stores nothing.

### When two devices save

If another device saved in between, KeePort does **not** overwrite the vault:

1. The vault on the server stays as it is.
2. KeePort answers `412 Precondition Failed`.
3. The file your app sent is kept as a conflict copy for the administrator.

What to do:

- **KeePass2Android:** choose **Merge** when the app reports the conflict.
- **Other apps:** reopen the vault from the server, check whether your change is there, and make it again if needed.
- If changes are missing, ask your administrator for the conflict copy (see [Admin console](Admin-Console#conflict-copies)).

### Things KeePort does not allow via WebDAV

| Action | Result |
|---|---|
| Delete a vault | Refused with `403`. Use the admin console. |
| Rename or move a vault | Refused with `403`. Rename in the admin console. |
| Save to a read-only vault | Refused with `403`. |
| Create a new vault | Not possible. Vaults are created or uploaded in the admin console. |

KeePort does not keep server-side locks. `LOCK` and `UNLOCK` answer so that apps work, but ETags are the conflict protection.

## Compatibility with the web vault

The web vault writes the vault the way KeePass apps expect. What you do in one place shows up in the others:

| Feature | Shared with KeePass apps |
|---|---|
| Folders and recycle bin | The folder tree is the same. Deleted folders and permanently deleted entries are removed in the apps when they sync. Moves are taken over when the apps merge. |
| Entry history | Earlier versions are stored in the vault as KeePass history. The web vault keeps the history within the vault's limits (KeePass defaults: 10 versions, 6 MiB). |
| Tags | Stored the KeePass way, so KeePass2Android, KeePassXC and KeePassium show them. Commas, semicolons and colons are not allowed in a tag. |
| Templates | Entries created from KeePass2Android templates (credit card, ID card, Wi-Fi, …) show the template's fields. New entries from a template are linked to it like in KeePass2Android. |
| Custom fields | Shown and edited, including protected fields. |
| Icons | Icons stored in the vault (for example by KeePassXC) are shown. *Since 0.14*, **Save website icon** stores a site's icon in the vault, so the apps show it too. |
| TOTP | Stored in the `otp` field as an `otpauth://` URI, which KeePass2Android and KeePassXC recognise. |
| Expiry date | Stored as the KeePass expiry date. |

After an app has synced a change, click **Reload** in the web vault to load it without entering the master password again (*since 0.8*).

## Problems

- **The app cannot connect (401):** see [WebDAV 401 in an app](FAQ-and-Troubleshooting#webdav-401-in-an-app).
- **The app cannot save:** ask your administrator to check **Logs → WebDAV logs** right after the save attempt. The status code shows the reason (see [WebDAV logs](Admin-Console#webdav-logs)).
- More in [FAQ and troubleshooting](FAQ-and-Troubleshooting).
