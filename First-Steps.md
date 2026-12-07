This page takes you from a freshly installed KeePort to a first user who opens a vault in the browser and on the phone. You need a running KeePort container (see [Installation and updates](Installation-and-Updates)) and access to its log. All steps except the last happen in the admin console.

## Overview

1. Create the first administrator with the setup token.
2. Create a user account for every person.
3. Create or upload a vault file.
4. Grant users access to the vault.
5. Create a WebDAV app password for each device.
6. Sign in to the web vault and unlock the vault.

## Step 1: Create the first administrator

On the first start, KeePort writes a one-time setup token to the [container log](Container-Log).

1. Show the token:

   ```bash
   docker compose logs keeport | grep -i "setup token"
   ```

   Use `sudo` on Synology. In Container Manager you find it under **Container → keeport → Log**; search for `setup token`.

   *Since 0.34* the token comes in a notice at the end of the start messages:

   ```text
   2026-12-07 09:13:58 WARN  [Setup] KeePort first-run setup: no administrator exists yet.
   2026-12-07 09:13:58 WARN  [Setup] 1. Open https://<this server>:8081/admin
   2026-12-07 09:13:58 WARN  [Setup] 2. Enter the one-time setup token: Xy3…
   2026-12-07 09:13:58 WARN  [Setup] 3. Create the administrator account.
   ```

   The notice repeats every 10 minutes until the administrator exists, so it is always near the end of the log — you do not need to scroll far or restart the container. The setup page says where to find it as well.
2. Open the admin console with **`https://`**: `https://<host>:8081/admin`.
3. Your browser warns about the self-signed certificate. This is expected. Accept it once (see [the admin certificate warning](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#the-admin-certificate-warning)).

   To use KeePort in German or French, pick the language in the menu at the top right of the page (*since 0.17*). Later you can change it under **Profile → Language**.
4. The page **Initial setup** opens. Enter:
   - **Setup token** – the token from the log.
   - **Username** – 3 to 64 characters: letters, digits, `.`, `_`, `-` and `@`.
   - **Email address** – a valid address.
   - **Password** – at least 10 characters, not the same as the username.
5. Click **Create admin**.

The token works only once. You are signed in and the **Dashboard** opens, and the log says `First administrator … created; the setup token is no longer valid.` The token stays valid until then, also across restarts. A wrong token is recorded as `SetupFailed` in the log and the audit log.

> If the log shows no setup token, an administrator already exists. Sign in at `/admin` instead.

## Step 2: Create users

Admin accounts can only use the admin console. To open vaults in the web vault or in a KeePass app, every person needs a regular user account – you too.

To create a user:

1. Click **Users** in the sidebar.
2. In **Create a user**, enter **Username**, **Email address** and **Password**.
3. Leave **Role** at **User**.
4. Click **Create user**.

Give the person their username and password. They can change the password later in the web vault (see [Account settings](Account-Settings)).

*Since 0.19:* with [e-mail set up](Admin-Console#e-mail), tick **Send an invitation by e-mail instead of setting a password** instead. The person gets a link and chooses the password themselves, so you never know it.

## Step 3: Create or upload a vault

Click **Vault files** in the sidebar. You have two options.

### Create a new vault

The vault is created and encrypted in your browser before it is uploaded. This needs a secure connection; the admin console uses HTTPS by default, so it works out of the box.

1. In **Create a vault**, enter a **Vault name**, for example `family.kdbx`. If you leave out `.kdbx`, KeePort adds it.
2. Enter a **Master password**.
3. Click **Create KDBX**.

Write the master password down in a safe place. KeePort never receives it and cannot recover it.

### Upload an existing vault

1. In **Upload a vault**, click the **KDBX file** field.
2. Select a `.kdbx` file. The upload starts as soon as you select it.

KeePort only accepts files with a real KDBX signature and a name ending in `.kdbx`. A name that is already in use is refused.

## Step 4: Grant permissions

A new vault has no access grants. Nobody can open it until you grant access.

1. In **Vault files**, find the vault in **Stored vaults**.
2. Click **Permissions** in its row. The **Vault permissions** panel opens.
3. For each user, choose:
   - **No access**
   - **Read only** – the user can open and read the vault, but not save changes.
   - **Read and write** – the user can also save changes.
4. Click **Save permissions**.

Only enabled accounts with the role **User** appear in the panel.

![Vault permissions panel](images/admin-permissions.webp)

## Step 5: Create a WebDAV app password

KeePass apps on phones and desktops connect via WebDAV. They do not use the account password. Each device gets its own app password, which you can revoke on its own.

1. Click **WebDAV credentials** in the sidebar.
2. In **Create a WebDAV credential**, choose the **User**.
3. Enter a **Label** for the device, for example `iPhone KeePassium`.
4. Enter an **App password** (at least 10 characters).
5. Click **Create credential**.
6. In **App credentials**, note the generated **Username** of the new row.

Give the person the generated WebDAV username and the app password. How to enter them in an app is described in [KeePass apps](KeePass-Apps).

## Step 6: Sign in to the web vault

The user now opens the web vault:

1. Open the web vault address, for example `https://vault.example.com`. Unlocking needs HTTPS (or `http://localhost`).
2. Sign in with the **user** account (not the admin account).
3. Select the vault under **Shared vaults** in the sidebar.
4. Enter the **Master password**, select a **Key file**, or both.
5. Click **Unlock vault**.

The master password and key file stay in the browser. Continue with [Web vault](Web-Vault).

## Next steps

- [Admin console](Admin-Console) – all admin pages in detail.
- [KeePass apps](KeePass-Apps) – connect phones.
- [Import and export](Import-and-Export) – move entries from another password manager into a vault.
- [Installation and updates](Installation-and-Updates) – backups and updates.
