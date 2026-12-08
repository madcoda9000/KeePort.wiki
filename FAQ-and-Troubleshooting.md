This page answers common questions and explains the error messages you may see in the web vault, the admin console and KeePass apps. Problems during installation (container does not start, ports, data folder) are covered in the [troubleshooting table of the deployment guide](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-troubleshooting).

## Passwords

### I forgot the master password of a vault

The vault cannot be opened again. KeePort never receives master passwords or key files, so neither KeePort nor the administrator can recover them. This is what zero-knowledge means.

If you still have the vault open somewhere (for example in a KeePass app that is unlocked), export or copy what you need. Otherwise only a backup that uses a password you still know helps.

### I forgot my account password

If e-mail is set up and your address is confirmed, click **Forgot password?** on the sign-in page (see [Forgot password?](Web-Vault#forgot-password)). Otherwise, ask an administrator to set a new one:

1. In the admin console, open **Users**.
2. Click **⋯** → **Edit…** in the user's row and type the new password.
3. Click **Save**.

The new password must have at least 10 characters and must not equal the username. Afterwards, change it yourself in the web vault (see [Account settings](Account-Settings)). The account password and the vault master passwords are independent of each other.

### I forgot the admin password

Another administrator can reset it under **Users**. KeePort has no password reset by email, so a second administrator account is a useful fallback.

### "Sign in with a passkey" is missing, or passkeys "need a domain name"

*Since 0.21.* Browsers offer passkeys only on an address with a domain name and HTTPS (or `localhost`), not on an IP address such as `https://192.168.1.20:8081`. Open KeePort with its domain, e.g. `https://vault.example.com`. If passkeys fail behind your reverse proxy with "The passkey could not be checked", your administrator sets `KEEPORT_PASSKEY_RP_ID` and `KEEPORT_PASSKEY_ORIGINS` (see the deployment guide).

### I lost my phone with the authenticator app

*Since 0.20.* If you have a [passkey](Account-Settings#passkeys) on another device, sign in with it. Otherwise sign in with one of your **recovery codes** (**Use a recovery code** on the second sign-in step), then turn off the authenticator app in your profile and set it up again on the new phone.

Without recovery codes, an administrator clicks **Reset 2FA** for your account under **Users**. If you are the only administrator, run on the server:

```bash
docker compose exec keeport keeport-admin reset-mfa <username>
# or (e.g. Synology over SSH)
sudo docker exec keeport keeport-admin reset-mfa <username>
```

The account is signed out everywhere and signs in with the password alone; set up a second factor again right away.

### Which password goes where?

| Password | Used for | Set by |
|---|---|---|
| Account password | Signing in to the web vault (user) or admin console (admin) | Administrator; users can change their own |
| WebDAV app password | One KeePass app on one device | Administrator under **WebDAV credentials** |
| Master password (and key file) | Unlocking a vault | Whoever created the vault; never sent to the server |

## Signing in

### I cannot sign in to the web vault with my admin account

That is by design. Admin accounts can only use the admin console. The web vault answers *Invalid username or password.* Ask for, or create, a separate account with the role **User**.

### "Invalid username or password."

- Check the username and password.
- The account may be disabled. An administrator can check the **Disabled** column under **Users**.
- Admin accounts cannot sign in to the web vault, and user accounts cannot sign in to the admin console.

### I am signed out right after signing in

You open KeePort over plain HTTP while `KEEPORT_COOKIE_SECURE=true` is set. Use the HTTPS address, or set it to `false` if you only use plain HTTP inside your LAN.

### "Too many wrong codes for this account"

*Since 0.35.1.* Ten wrong codes for the second factor within 15 minutes lock the codes of the account for 15 minutes — also for new sign-ins with the password. Wait, then sign in again. If you did not enter these codes yourself, someone knows your password: change it right away (**Profile → Password**).

### KeePort does not start: "no admin port is set"

*Since 0.35.1.* KeePort was started without the `docker-compose.yml` of the release (e.g. with `docker run` or a container template) and without an admin port. Use the release's `docker-compose.yml`, or set `KeePort__AdminPorts__0=8081` and `ASPNETCORE_URLS=http://+:8080;http://+:8081` — see [The image](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-the-image).

### "Too many sign-in attempts" or "Too many requests. Wait and try again."

You hit a rate limit (`429 Too Many Requests`). By default, KeePort allows 10 sign-in attempts and 60 WebDAV requests per minute per IP address.

*Since 0.30*, the sign-in pages of the web vault and the admin console show a card instead of an error line: it says why signing in is paused, counts down the seconds and opens the sign-in again by itself when the time is up. Your username stays filled in; reloading the page keeps the pause.

![Card shown while signing in is paused](images/vault-sign-in-paused.webp)

- Wait until the countdown ends (at most a minute) and try again.
- If every device is affected at once, KeePort probably sees all of them with the address of your reverse proxy. Check the **Client IP** in **Logs → WebDAV logs**. If it is the same for all devices, [trust your reverse proxy](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-trust-your-reverse-proxy).
- Otherwise an administrator can raise the limits under **Settings → Rate limits**.

## Connection and certificate

### "Secure connection required"

The page was opened over plain `http://` with an IP address or host name. Browsers only provide the encryption functions KeePort needs over HTTPS or on `http://localhost`. You see the notice:

- on the web vault's sign-in page and when you unlock a vault;
- in the admin console's **Create a vault** card.

What to do:

- Open the web vault through its HTTPS address (reverse proxy).
- Open the admin console with `https://<host>:8081/admin`.
- Or use an SSH tunnel to `http://localhost`.

Signing in, uploading and downloading files, users, permissions, settings and logs work without HTTPS. KeePass apps are not affected. See [Secure connection required](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-secure-connection-required). The older error `randomBytes is not a function` has the same cause.

### My browser warns about the certificate on the admin port

This is expected. The admin console uses a self-signed certificate that KeePort creates on first start.

1. Choose **Advanced → Proceed** (Chrome, Edge) or **Advanced → Accept the Risk and Continue** (Firefox).
2. The browser remembers the exception.

To make sure you are talking to your own KeePort, compare the SHA-256 fingerprint in the browser's certificate details with the **SHA-256 fingerprint** on the admin **Dashboard** or in the container log (`docker compose logs keeport | grep -i "fingerprint"`). See [the admin certificate warning](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#the-admin-certificate-warning).

### The admin console does not load

- Use **`https://`**. Plain `http://` to the admin port fails with errors such as "connection reset".
- Use the admin port (`8081` by default). On the web vault port, `/admin` returns `404`.
- Check `KEEPORT_ADMIN_BIND` and `KEEPORT_ADMIN_HOST_PORT` in `.env`.
- If KeePort does not start at all and Docker reports `port is already allocated`, another program uses the port. Set `KEEPORT_ADMIN_HOST_PORT` (or `KEEPORT_HTTP_HOST_PORT`) to a free port, run `docker compose up -d` and use the new port in the address. See [Ports already in use](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#ports-already-in-use).

## Vaults and permissions

### I see "No shared vaults yet"

No administrator has granted you access to a vault yet. Ask for access. The administrator sets it under **Vault files → Permissions**.

### "This vault is read-only for your account."

You have **Read only** access. The vault shows a **Read-only** badge. You can view entries and history but cannot save changes. Ask an administrator for **Read and write**.

In a KeePass app, the same situation shows up as a failed save with `403`.

### The vault does not unlock

If **Unlock vault** shows an error, the master password or key file is usually wrong. Check the keyboard layout and Caps Lock. If the vault uses a key file, select it under **Key file**. If the vault uses both, enter the password and select the key file.

### A save fails with a conflict

Message in the web vault:

> The vault changed on the server. Your submitted version was saved as a conflict copy for an administrator. Close and reopen the vault to load the latest version.

Someone else (another browser or a KeePass app) saved the vault after you opened it. KeePort did not overwrite their change. Your version was kept as a conflict copy that only administrators see.

1. Lock the vault and unlock it again, or click **Reload**, to load the latest version.
2. Check whether your change is there. If not, make it again.
3. If you need your lost version, ask an administrator for the conflict copy.

For folder changes and moves the message ends with *Your change was not saved.* The web vault then reloads the last saved version, so it never shows changes that are not on the server.

### Why are there `.conflict-…` files in Vault files?

These are conflict copies. Each one is a save that arrived after someone else had already saved. Administrators can download them, share them with the person via **Permissions**, or delete them. See [Conflict copies](Admin-Console#conflict-copies).

### Can I get back an older version of a vault file?

Yes (*since 0.18*). Every save keeps the previous state on the server. An administrator opens **Vault files → Versions** for the vault and downloads or restores the version — see [Vault versions](Admin-Console#vault-versions). By default the last 30 versions of each vault are kept, for at most 90 days. For older states, use your backups. Older versions of single entries are also kept inside the vault as entry history (see [History and tags](History-and-Tags)).

### I deleted a vault by mistake

An administrator can restore it: **Vault files → Show deleted → Restore**.

## KeePass apps

### WebDAV 401 in an app

`401` means KeePort did not accept the credentials. Note that every app gets one `401` before it sends its credentials; that one is normal. If the app keeps failing:

- **Username:** use the generated WebDAV username from **WebDAV credentials** (for example `anna-iphone-keepassium`), not your account name.
- **Password:** use the WebDAV app password, not your account password or the master password.
- **Revoked:** the credential may have the status **Revoked**. Ask for a new one.
- **Account:** the owning account may be disabled, deleted or have the role **Admin**. WebDAV only works for enabled **User** accounts.

### WebDAV 403 in an app

- The vault is read-only for you and the app tried to save.
- The app tried to delete or rename a vault. Both are only possible in the admin console.

### A KeePass app cannot save

An administrator can check **Logs → WebDAV logs** right after the save attempt and look at the `PUT` or `MOVE` request:

| Status | Meaning and fix |
|---|---|
| `412 Precondition Failed` | Someone saved in between. In KeePass2Android choose **Merge**. An administrator can provide the conflict copy if needed. |
| `428 Precondition Required` | The app neither sent `If-Match` nor downloaded the vault with this app password. Reopen the vault from the server in the app, then save again. |
| `404` on a temporary name | The app uses a temporary file name pattern KeePort does not know. |
| `429 Too Many Requests` | Wait for the time in `Retry-After`. See [Too many requests](#too-many-requests-wait-and-try-again). |

### Does KeePassXC sync with KeePort?

Not directly. KeePassXC works with downloaded and uploaded files. See [KeePassXC](KeePass-Apps#keepassxc).

### A change from my phone does not show in the web vault

Click **Reload** next to **Lock vault**. It loads the latest version from the server without asking for the master password again (*since 0.8*).

## Administration

### The admin console shows "Your data may not be backed up"

KeePort's data is in a Docker volume or not mounted, so NAS backup tools may miss it. Open **Settings → Data storage** for details and follow [Move data from the Docker volume to a folder](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#move-data-from-the-docker-volume-to-a-folder).

### I cannot delete or disable an administrator

KeePort keeps at least one enabled administrator. The last one cannot be disabled, changed to **User** or deleted. You also cannot delete your own account.

### There is no setup token in the log

An administrator already exists — *since 0.34* the log says `First administrator … created; the setup token is no longer valid.` Sign in at `/admin`.

### A message shows an "Error ID"

*Since 0.34.* Something went wrong on the server. Search the [container log](Container-Log#error-ids) for the ID, e.g. `docker compose logs keeport | grep -A 20 1a2b3c4d`, and include the lines when you report the problem.

### The WebDAV log shows the same Client IP for every device

That is the address of your reverse proxy. Set `KEEPORT_TRUSTED_PROXIES=gateway` if the proxy runs on the same host, otherwise add its address. See [Trust your reverse proxy](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-trust-your-reverse-proxy).

### Devices in my Wi-Fi show my own public IP in the WebDAV log

Your proxy setting works. The device uses the public name of KeePort even at home, so the request goes to your router, which sends it back to the NAS (*NAT reflection*) and replaces the device's address with your public IP. On mobile data the log shows the device's real address.

To see the LAN addresses, let your home network resolve the public name to the NAS's LAN IP (local DNS, e.g. a host override in OPNsense, Pi-hole or AdGuard Home). The certificate stays valid and the apps need no change. On Android, set **Private DNS** to *Automatic* or *Off*, otherwise the phone bypasses your local DNS. Step-by-step: [Devices at home show your own public IP](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#devices-at-home-show-your-own-public-ip).

### E-mails from KeePort do not arrive

1. In the admin console, open **Settings → E-mail** and click **Send test e-mail**. If it fails, the message is the mail server's answer — usually a wrong port/security combination (587 with STARTTLS, 465 with SSL/TLS), wrong credentials, or a server that does not accept the sender address.
2. Open **Logs → E-mail log** (*since 0.23*). It shows each e-mail with recipient, status and the mail server's error. *Sent* means the mail server accepted it — then look at the spam folder and the address. *Retrying* or *Given up* shows why it failed. E-mails are retried after 1, 5, 15 and 60 minutes, then given up.
3. Check the recipient's spam folder. Many providers want the sender address to belong to the SMTP account.
4. Notifications and reset links go only to **confirmed** addresses (Profile → **Send code**).

### KeePort stops with "The data in /data was last used by KeePort …"

*Since 0.35.* An older version was started on data that a newer version already brought up to date, for example after changing `KEEPORT_VERSION` back. KeePort stops before it changes anything. Start the newer version again (remove or raise `KEEPORT_VERSION` in `.env`, or run the update script). Going back to an older version needs a [backup](Backup-and-Restore) made with that version, restored into an empty data folder. See [Versions and going back](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#versions-and-going-back).

### After an update the browser still shows the old version

*Fixed in 0.6.1.* Since then a new release appears on the next page load. Check the version badge in the sidebar. If it still shows the old version, reload the page.
