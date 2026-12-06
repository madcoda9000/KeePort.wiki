*Since 0.31 (beta).* **KeePort Connect** fills and copies logins from your KeePort vaults in Chrome, Edge, Brave and Firefox. It works like a KeePass app: it downloads the encrypted vault files over WebDAV with an app password and decrypts them only inside the extension, with your master password.

![KeePort Connect with the matching entry for github.com](images/extension-popup.webp)

## Install

| Browser | How |
|---|---|
| Chrome, Edge, Brave | *Since 0.32.* Install it from the [Chrome Web Store](https://chromewebstore.google.com/detail/keeport-connect/ffjhbcoajeocklbenmjalhmbjiadcikg). Edge asks once to allow extensions from other stores. The extension updates itself. |
| Firefox 140 or newer (desktop) | Not on addons.mozilla.org yet (in review). Download `keeport-connect-firefox-<version>.zip` from the [Releases page](https://github.com/madcoda9000/KeePort/releases) and unpack it. Open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on…** and choose `manifest.json`. Firefox removes it when it restarts. |

## Set up

1. Ask your administrator for a **WebDAV app password** for this browser (admin console → **WebDAV credentials**), or create it yourself if you are the administrator. Use one per browser, e.g. `Laptop – Chrome`.
2. Click the KeePort Connect icon → **Open settings**.
3. Enter the **KeePort address** (the address of your web vault, e.g. `https://vault.example.com`), the **WebDAV username** and the **app password**.
4. Click **Test connection**. The browser asks once whether the extension may reach this address – allow it. The extension cannot reach any other site.
5. Choose the **Vault to unlock first** and click **Save**.

![Settings of KeePort Connect](images/extension-options.webp)

## Unlock

Click the icon, choose the vault, enter its **master password** and click **Unlock**. For a vault with a key file, click **Unlock with a key file…**: a small window opens where you choose the file (the key file is read only for unlocking and never stored). **Unlock another vault** adds more vaults; search and matching then cover all of them.

## Fill and copy

Open the login page, click the icon: **For this page** lists the entries whose URL fits the site, marked **This site**, **Subdomain** or **Same domain**.

- **Fill** fills username and password. On sign-ins with two steps (first the username, then the password), click **Fill** again on the second step. The form is never submitted for you.
- **Fill code** fills the current TOTP code into the one-time-code field (or the field that has the focus).
- The copy buttons copy the username, the password or the TOTP code. Passwords and codes leave the clipboard after 30 seconds.
- The search field finds entries in all unlocked vaults by title, username, URL and folder. Entries that do not fit the page can be copied, but not filled.

Which entries fit a page: the entry's URL must belong to the same site. `accounts.google.com` fits an entry `https://google.com`, `google.com.evil.example` does not – that protects you from look-alike phishing sites. IP addresses and names without a dot (a router, a NAS) must match exactly, including the port.

If the page uses plain `http://` but the entry belongs to an `https://` site, the extension asks before filling:

![Warning before filling an unencrypted page](images/extension-insecure.webp)

## Save a new login

*Since 0.32.* Type your username and password into the page's login or sign-up form, but before you submit it, click the KeePort Connect icon → **New login** (+) → **Take from this page**. The form takes over username, password and the website; give it a title, choose the vault and the folder and click **Save**. **Generate password** (dice) fills in a random password of 20 characters for a sign-up.

If an entry for this site with the same username exists already, the extension asks whether to update its password instead of creating a second entry.

![Saving a new login with KeePort Connect](images/extension-new-login.webp)

## Edit an entry

*Since 0.32.* **Edit** (pencil) next to an entry opens its title, username, password, website, notes and TOTP secret (an `otpauth://` address or the Base32 secret; empty removes TOTP). After changing a password on a website, **Take the new password from this page** copies it from the page's form. The previous state of the entry stays in its history, as in the web vault; folders, tags, attachments and custom fields stay as they are.

Saving writes the vault to KeePort right away, so the change is in the web vault and on your phone too. If someone else saved the vault in the meantime, the extension applies your change to the newest version. If that person changed **the same entry**, nothing is overwritten: the extension says so and shows the newest values, so you can redo your change.

Saving needs an app password with **read and write** permission on the vault; with read-only permission the extension shows no edit buttons.

## Locking

The vaults lock after 15 minutes without using the extension, when your screen locks, when you close the last browser window (also if the browser keeps running in the background, as Edge does with its startup boost), and when you click the lock button. Change the time in the settings under **Locking and clipboard**.

## Privacy and security

- The master password and key files are never stored. The decrypted vault exists only in the extension's memory.
- The extension stores the KeePort address, the WebDAV username and the app password in this browser profile, like a KeePass app does. The app password opens only the encrypted files.
- HTTPS only: plain `http://` addresses are refused (except `localhost`).
- The extension reaches a web page only when you click its icon there, and only to fill a form.
- Its requests appear in the admin console under **Logs → WebDAV logs**; revoking the app password stops it at once.

## Limits of the beta

- Login forms inside embedded frames cannot be filled yet; the popup says so, copying still works.
- New logins are not offered for saving automatically after you submit a form; save them with **New login → Take from this page**.
- Folders, tags, attachments and custom fields are edited in the web vault.
- Firefox: without a signed version, the add-on has to be loaded again after each restart.

See also the setup in the [deployment guide](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md#-browser-extension-beta).
