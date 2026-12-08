KeePort is built so that the server never needs to know what is inside your vaults. This page explains what the server can and cannot see, which connections to the internet exist and when, and which protections are built in. It is meant for users who want to understand what they trust, and for administrators who run the server.

## Zero-knowledge

- The server stores `.kdbx` files as encrypted blobs. It never parses their contents.
- Your master password and key file never leave your device. Decryption, editing and re-encryption happen only in the browser or in the KeePass app.
- A save sends the newly encrypted file back to the server. The server only checks that it is a KDBX file and that it is based on the current version.
- Administrators manage files and access, but cannot open a vault without its master password.
- Import and export files are read and created only in your browser (*since 0.24*). The server never receives a CSV or JSON file, only the encrypted vault when it is saved. An exported CSV file is not encrypted; delete it when you no longer need it. See [Import and export](Import-and-Export).

This also means: **nobody can recover a forgotten master password**, not even the administrator. See [FAQ and troubleshooting](FAQ-and-Troubleshooting#i-forgot-the-master-password-of-a-vault).

## What the server can and cannot see

| KeePort sees | KeePort never sees |
|---|---|
| Encrypted `.kdbx` bytes | Master passwords and key files |
| File names, sizes, revisions, timestamps | Entry titles, usernames, passwords |
| Users, permissions, hashes of account and WebDAV app passwords | URLs, notes, TOTP secrets, attachments |
| WebDAV request metadata (method, path, status, credential, client IP, some headers, size, duration) | Anything inside a vault |
| Sign-in counts per hour, without names or IP addresses | |
| The host name of a website, only when a user clicks **Save website icon** | |
| Shared secrets: label, owner, vault, validity, views, recipient address (if given) | The content of a shared secret and the key in its link |

Account settings that you choose in the web vault, such as auto-lock time or whether website icons are loaded, are stored on the server with your account.

## Outgoing connections

KeePort makes one outside connection by itself: the update check (*since 0.29*). Every other one below is off until a user turns it on or uses it.

| Connection | From | When | Who sees what |
|---|---|---|---|
| Update check | The KeePort server | Two minutes after the start and then every 12 hours, unless an administrator turns it off under **Settings → Updates** or the server sets `KEEPORT_UPDATE_CHECK=false`. | GitHub (`api.github.com`) sees the server's IP address when the server reads KeePort's public release list. No version number, users or vault data are sent. KeePort keeps only the version numbers and whether a release contains security fixes; release notes are not shown. |
| Website icons | Your browser | Only if you turn on **Load website icons** in [Account settings](Account-Settings) (*since 0.11*). | Each website sees your IP address when your browser loads its icon. The KeePort server never sees the URLs. |
| Save website icon | The KeePort server | Only when a user clicks **Save website icon** in an entry (*since 0.14*). | The server downloads the icon once. It sends only the host name of the site. The browser then stores the icon in the vault. |
| Have I Been Pwned | Your browser | Only if you turn on **Check passwords against Have I Been Pwned** in your account settings (*since 0.14*). | The browser sends only the first 5 characters of each password's SHA-1 hash, with padding, and compares the rest locally. Neither the passwords nor the KeePort server are involved. |

The update script for Synology and QNAP contacts GitHub to find and download a release, but only when an administrator runs it.

The [browser extension](Browser-Extension) (*since 0.31*) talks only to your own KeePort, over WebDAV with an app password. It stores the address, the WebDAV username and the app password in the browser profile, never the master password; it decrypts vaults only in its own memory and reaches a web page only when you click its icon there.

### Website icon downloads by the server

When a user clicks **Save website icon**, the server fetches the icon because browsers cannot read images from other sites. These downloads:

- reach public HTTPS sites only;
- refuse addresses in your network, loopback and reserved ranges, also after redirects;
- are limited in size, time and rate;
- are stored in the vault as a 32×32 PNG.

To turn the server download off completely, set `KEEPORT_FAVICON_DOWNLOAD=false` in `.env` and run `docker compose up -d`. Do this if the server has no internet access or must not contact other sites. Users then get the message *Downloading website icons is turned off on this server.* Icons already stored in vaults are still shown.

## Content-Security-Policy

KeePort sends a strict Content-Security-Policy, so the pages can only load code from KeePort itself.

| Area | Allows in addition to KeePort itself |
|---|---|
| Admin console | Nothing. Images only from KeePort and data URLs. |
| Web vault | HTTPS images (for opt-in website icons) and connections to `https://api.pwnedpasswords.com` (for the opt-in breach check). |
| Page for shared secrets (`/s/…`) | Nothing. Images only from KeePort and data URLs; no forms may be sent anywhere. |
| API and WebDAV | Nothing; these responses never render pages. |

## Accounts and roles

- **Admin** accounts can only use the admin console. **User** accounts can only use the web vault and WebDAV. A stolen admin password does not open the web vault, and a user password does not open the admin console.
- Account passwords and WebDAV app passwords are stored as Argon2id hashes.
- Passwords must have at least 10 characters and must not equal the username.
- Every KeePass app gets its own WebDAV app password, which can be revoked on its own.

## Sessions

- After sign-in, the browser gets a session cookie. It is `HttpOnly` and `SameSite`, and changes are protected by CSRF tokens.
- Over HTTPS the cookie is always `Secure`. Set `KEEPORT_COOKIE_SECURE=true` when KeePort is served over HTTPS.
- The admin console and the web vault use separate sessions.
- A session lasts 12 hours by default and is extended while you keep using KeePort, but *since 0.35.1* for at most 7 days; then you sign in again.
- **Sign out** ends the session on the server.
- *Since 0.35.1*, changing your password signs out all your other browsers.
- Disabling an account stops its sessions and its WebDAV app passwords at once; *since 0.35.1* the sessions are deleted, so they do not come back when the account is enabled again. The same happens when an administrator changes an account's role. Deleting an account removes its sessions.
- *Since 0.35.1*, ten wrong second-factor codes within 15 minutes lock the account's codes for 15 minutes, so a known password does not allow guessing the code.

In the web vault, an unlocked vault also locks automatically. Details are in [Web vault](Web-Vault) and [Account settings](Account-Settings).

## Rate limits

Rate limits slow down password guessing. They count requests per minute per client IP address.

| Limit | Default | Applies to |
|---|---|---|
| Sign-in and setup | 10 | Sign-in to the admin console and the web vault, and the first-run setup. Session checks and sign-out are not counted. |
| WebDAV | 60 | All WebDAV requests, counted before authentication, so wrong passwords count too. |

Over the limit, KeePort answers `429 Too Many Requests` with a `Retry-After` header. Administrators change the limits under **Settings** in the admin console (see [Admin console](Admin-Console#rate-limits)).

Behind a reverse proxy, KeePort only accepts the real client address from proxies listed in `KEEPORT_TRUSTED_PROXIES`. Catch-all entries such as `0.0.0.0/0` are refused at startup. See [Trust your reverse proxy](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-trust-your-reverse-proxy).

## No silent overwrites

KeePort never overwrites a newer version of a vault with an older one.

- Every vault has a revision and an ETag. A save is only accepted if it is based on the current version.
- KeePass apps that do not send `If-Match` are checked against the version their app password last downloaded.
- A stale save leaves the vault untouched. The submitted file is kept as a conflict copy without access grants, so only administrators see it.
- Files are written atomically (temporary file, flush to disk, rename), so a crash does not leave a half-written vault.
- Deleting a vault in the admin console is a soft delete that can be restored. Vaults cannot be deleted or renamed via WebDAV.

See [Conflict copies](Admin-Console#conflict-copies) and [How sync and conflicts work](KeePass-Apps#how-sync-and-conflicts-work).

## Logging

- The WebDAV log records method, path, status, credential, client IP, `If-Match`, `Depth`, `Destination`, `Overwrite`, size and duration. It never records passwords or file contents. Administrators see the latest 5,000 requests.
- Sign-ins are counted per hour without names, IP addresses or passwords, and the counts are kept for 30 days.
- The audit log (*since 0.16*) records who signed in and who changed users, vaults, permissions, app passwords and settings: time, action, account name, target, a short detail, IP address and browser. It never records passwords, tokens or vault contents. At a failed sign-in the typed username is stored, even if no such account exists. Entries are kept for 365 days by default (adjustable, at most 50,000 entries) and only administrators can read them. Every user sees their own last 20 sign-in attempts in the [account settings](Account-Settings#recent-sign-ins).

## E-mail

*Since 0.19.* E-mail is optional and off until an administrator sets up an SMTP server.

- E-mails never contain passwords, master passwords or vault content. Codes and links are one-time: a confirmation code is valid for 30 minutes (5 attempts), a reset link for 30 minutes, an invitation for 48 hours.
- Links carry 256 random bits after `#` in the address, so the token is not sent to the server or the reverse proxy when the page loads; KeePort stores only its SHA-256 hash.
- "Forgot password?" answers the same whether an account exists or not, works only for user accounts with a confirmed address, and is limited to 3 links per hour and account.
- The SMTP password is encrypted with ASP.NET Core Data Protection; the key is in `/data/keys`. Queued e-mails lose their content as soon as they are sent and are deleted after 7 days.
- Your mail provider sees who receives which e-mail from KeePort, like for any e-mail.

## Sharing secrets

*Since 0.26.* A [shared secret](Sharing-Secrets) is encrypted in the sender's browser with AES-256-GCM. The key is random (256 bits) and only in the part of the link after `#`; browsers do not send that part to the server, and it does not appear in reverse proxy logs.

- With a recipient password, the key is derived from the link key and the password (Argon2id, 64 MiB). The server receives a separate proof derived from both and keeps only its hash; it hands out the ciphertext only for the right proof. So a wrong password does not use up a view, and ten wrong attempts lock the link.
- The ciphertext is deleted after the last view, on expiry (checked every hour), on revocation and when a link is locked. The metadata (label, owner, vault, validity, views, recipient address) stays 30 days for the lists and the audit log.
- **Link by e-mail from KeePort:** the server sees the key while it queues the e-mail, and so does the mail provider. This option therefore requires a recipient password, which KeePort never sends. The e-mail body is removed from the database as soon as it is sent.
- **E-mail code:** the code is stored as a hash, is valid for 10 minutes, and at most five codes are sent per link.
- The public routes are limited to 30 requests per minute and client address.

## Two-factor sign-in

*Since 0.20.*

- TOTP follows RFC 6238 (HMAC-SHA1, 30 seconds, 6 digits); codes one step before or after are accepted, and each code works only once.
- The TOTP secret is encrypted with ASP.NET Core Data Protection (key in `/data/keys`). Recovery codes (80 random bits each), e-mail codes and the token between password and code are stored only as SHA-256 hashes.
- The QR code is drawn in the browser; the secret is not sent to any other service.
- After a correct password there is no session yet; it follows only after the code. Five wrong codes or 10 minutes end the attempt, and wrong codes count as failed sign-ins.
- Turning a factor on or off needs the account password; the owner is told by e-mail. While codes by e-mail are on, the address cannot be changed, so a stolen session cannot move the second factor to another mailbox.
- WebDAV app passwords are not affected; they are already per device and revocable.

### Passkeys

*Since 0.21.*

- Passkeys use WebAuthn, checked on the server with the fido2-net-lib library. KeePort stores only the public key, the signature counter and the domain; the private key never leaves the device or password manager.
- A passkey is bound to its domain, so a look-alike phishing site cannot use it. Each sign-in ceremony works once within 5 minutes; a signature counter that does not go up (a sign of a copied key) is refused.
- Signing in without a password requires user verification (fingerprint, face or PIN). Attestation is not requested, so KeePort does not learn the device model.

## Network exposure

- The admin console only answers on its own port and uses HTTPS with a self-signed certificate. Never make it reachable from the internet. See [Who can reach the admin console?](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#who-can-reach-the-admin-console)
- Use HTTPS (for example through a reverse proxy) before you expose the web vault or WebDAV beyond your LAN. The web vault cannot unlock vaults without HTTPS anyway.
