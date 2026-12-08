The account settings hold the preferences of your KeePort account: your contact email address, the interface language, how the web vault behaves (auto-lock, clipboard clearing, website icons, breach check) and your account password. The settings are stored on the server for your account, so they apply in every browser you sign in with. They never contain anything from inside a vault.

## Open the account settings

1. Sign in to the web vault.
2. Click **Profile** at the bottom of the sidebar.

The window **Account settings** opens. *Since 0.20.1* it has a menu on the left (a row at the top on narrow screens), and only the chosen area is shown:

| Area | Contents |
|---|---|
| **Account** | [Contact information](#contact-information) with e-mail confirmation, [Language](#language) |
| **Password** | [Change account password](#change-account-password) |
| **Two-factor sign-in** | [Passkeys](#passkeys), [Authenticator app](#authenticator-app), [codes by e-mail](#codes-by-e-mail), [recovery codes](#recovery-codes) (*since 0.21* split from **Security**) |
| **Sign-ins** | [Recent sign-ins](#recent-sign-ins) |
| **Notifications** | [E-mail notifications](#e-mail-notifications) |
| **Vault** | [Vault preferences](#vault-preferences): auto-lock, clipboard, website icons, breach check |

Each section has its own save button, and only the section whose button you click is saved. The language is saved as soon as you pick one.

![Account settings](images/vault-account-settings.webp)

## Language

*Since 0.17.*

KeePort can be used in **English**, **German** (Deutsch) and **French** (Français). Choose under **Language**:

| Option | Effect |
|---|---|
| **Automatic** | Follows the language of your browser; English if the browser prefers none of the three. The option shows which language that currently is. |
| **Deutsch**, **English**, **Français** | Always this language. |

The choice is saved immediately and stored on your account, so it applies in every browser you sign in with — in the web vault and, for administrators, in the admin console. Dates, times and numbers follow the language too.

Before you sign in, use the language menu at the top right of the sign-in page. The browser remembers that choice; once you sign in, a language stored on your account takes precedence.

Contents of your vaults are never translated: entry titles, folder names and field names stay exactly as they are in the KDBX file.

## Keyboard shortcuts

*Since 0.25.*

Below the language, **Keyboard shortcuts** turns the [keyboard shortcuts](Keyboard-Shortcuts) on or off. They are on by default. Turn them off if they get in the way of voice control or a screen reader. The choice is saved immediately and stored on your account; for administrators it applies to the admin console too.

## Contact information

| Option | What it does |
|---|---|
| **Email address** | Your contact address. It is shown below your username in the sidebar. The field is required and must be a valid email address. |

Click **Save email address** to save it. *Since 0.35.1*, a new address needs your **current password** as well, so nobody can move your account to another mailbox from a browser you left open.

### Confirm your e-mail address

*Since 0.19.* Once your administrator has set up e-mail, the address shows **Not confirmed** until you confirm it:

1. Click **Send code**. KeePort e-mails you a 6-digit code (valid for 30 minutes).
2. Enter the code and click **Confirm**.

Only a confirmed address gets security notifications and [Forgot password?](Web-Vault#forgot-password) links. If you change the address, it has to be confirmed again, and the previous address gets a short notice. Accepting an [invitation](Web-Vault#invitation-link) confirms the address too.

### E-mail notifications

*Since 0.19.* KeePort e-mails your confirmed address when:

| Event | Can be turned off |
|---|---|
| Your account signs in from a browser or device it has not used in the last 90 days | Yes — **Sign-ins from a new browser or device** |
| An administrator creates a WebDAV app password for you | Yes — **New WebDAV app passwords** |
| Your account password is changed or reset | No |
| Your e-mail address is changed (sent to the previous address) | No |

The e-mails name the time, browser and IP address, never a password. If you did not do it, change your account password and tell your administrator.

## Vault preferences

| Option | What it does | Default |
|---|---|---|
| **Auto-lock delay (minutes)** | How long the vault stays unlocked while you do not use it. *Since 0.35.2* this counts in the background and in front: any key, click, touch or scroll in the KeePort tab starts the time again. Allowed: 1 to 1440 minutes. | 5 |
| **Clear clipboard after (seconds)** | Copied passwords, usernames, codes and field values are removed from the clipboard after this time. 0 turns clearing off. Allowed: 0 to 600 seconds. *Since 0.11.* | 30 |
| **Load website icons** | Shows the favicon of each entry's website in the table and the form. *Since 0.11.* | Off |
| **Check passwords against Have I Been Pwned** | Adds the breach check to the [security report](Security-Report). *Since 0.14.* | Off |

Click **Save preferences** to save them.

### Expiry reminder

*Since 0.22.* **Expiry reminder (days)** decides how many days before its expiry date an entry is marked and listed under **Expiring soon** (default 30, 0–365, 0 turns it off). See [Entries](Entries#reminder-before-the-expiry-date).

### Clipboard clearing

- After each copy, KeePort tells you when the clipboard is cleared, for example "Password copied. The clipboard is cleared in 30 seconds."
- Copying again restarts the timer.
- When the vault locks, a value still waiting to be cleared is removed at once.
- Browsers only allow KeePort to change the clipboard while the KeePort tab is in front. If you switch to another tab or app before the time is up, the value may stay in the clipboard. Clear it yourself in that case, for example by copying something else.

### Load website icons

When this is on, your browser requests each site's favicon directly from that site.

- The site sees your IP address and may conclude that you have an account there.
- The KeePort server never sees these addresses.
- Icons stored in the vault, for example by KeePassXC, are always shown, whether this option is on or off.
- With this option on, the entry form also offers **Save website icon**. See [Entries](Entries#save-the-website-icon).

### Check passwords against Have I Been Pwned

When this is on, the security report shows passwords that appear in known data breaches.

- Your browser sends only the first 5 characters of each password's SHA-1 hash to `api.pwnedpasswords.com` and compares the rest locally.
- The password itself never leaves your browser.
- The service sees your IP address.

Details: [Security report](Security-Report#breach-check-with-have-i-been-pwned).

## Change account password

This changes the password you use to sign in to KeePort. It does **not** change the master password of any vault.

1. Enter your **Current password**.
2. Enter the **New password** and repeat it in **Confirm new password**.
3. Click **Change password**.

The new password must:

- have at least 10 and at most 256 characters,
- not be the same as your username.

If the two new passwords differ, KeePort says "New passwords do not match." If the current password is wrong, the change is refused.

To change a vault's master password, use a desktop KeePass app. The web vault has no option for it.

## Two-factor sign-in

*Since 0.20.* A second factor protects your account if someone learns your password: after the password, KeePort asks for a 6-digit code. WebDAV app passwords in KeePass apps are not affected.

### Passkeys

*Since 0.21.* A passkey signs you in with your fingerprint, face or device PIN, a password manager with passkeys, or a security key — no password to type, and it cannot be phished, because the browser only uses it on the right address.

1. Under **Two-factor sign-in → Passkeys**, click **Add a passkey**.
2. Enter your account password and a **Name** (suggested from your browser, e.g. "Chrome on Windows").
3. Click **Add a passkey** and confirm in the dialog of your browser or device.

The list shows each passkey with the domain it works on, when it was added and last used. **Remove** (with your account password) deletes it in KeePort; also delete it on the device or in the password manager.

- **Sign in with a passkey** on the sign-in page needs neither username nor password.
- If you sign in with your password, KeePort then asks for the passkey (**Continue with passkey**). With a passkey, the password alone is no longer enough.
- Passkeys need the address with a **domain name and HTTPS**. On an IP address (often the admin console) the browser cannot use them, and the profile says so.
- A passkey works only on the domain it was created on. Your first second factor (passkey, app or e-mail) creates the [recovery codes](#recovery-codes).

### Authenticator app

1. Under **Two-factor sign-in → Authenticator app**, click **Set up** and enter your account password.
2. Scan the QR code with an authenticator app such as Aegis, 2FAS, Google Authenticator or KeePassXC, or type in the **Key**.
3. Enter the 6-digit code the app shows in **Code from the app** and click **Turn on**.

![Setting up an authenticator app](images/vault-2fa-setup.webp)

### Codes by e-mail

If your administrator allows it and your [address is confirmed](#confirm-your-e-mail-address), **Codes by e-mail → Turn on** (with your account password) sends a code to your address at each sign-in. E-mail is weaker than an authenticator app: whoever can read your mailbox and knows your password can sign in. While codes by e-mail are on, your e-mail address cannot be changed; turn them off first.

### Recovery codes

When you turn on your first factor, KeePort shows **10 recovery codes** once. **Copy** them or **Download as .txt** and keep them somewhere safe, for example as an entry in a vault. Each code works once, in place of a code from the app or the e-mail. **Create new codes** (with your account password) replaces them all; the profile shows how many are left.

![Recovery codes](images/vault-2fa-recovery-codes.webp)

### Turn it off

**Turn off** needs your account password; for the authenticator app also a code from it or a recovery code. If your administrator requires two-factor sign-in, the last factor cannot be turned off. You get an e-mail about every change.

### Required by your administrator

If your administrator requires a second factor and you have none, KeePort shows **Set up two-factor sign-in** right after you sign in. Set up the authenticator app (or confirm your address and turn on codes by e-mail), then click **Continue**. Until then nothing else works.

## Recent sign-ins

*Since 0.16.*

At the bottom of the account settings, **Recent sign-ins** lists the last 20 sign-in attempts on your account, newest first: successful ones with a green check, failed ones with a red cross, each with time, browser and IP address.

If you see a sign-in that was not you, change your account password right away and tell your administrator. Failed attempts alone usually mean someone mistyped or tried your username; the [rate limits](Admin-Console#rate-limits) slow down guessing.

## Shares

*Since 0.26.* When sharing is allowed for you, **Shares** lists the links you created, with status and views, and lets you revoke active ones. See [Sharing secrets](Sharing-Secrets#your-shares).

## Colour theme

The colour theme is not part of the account settings. Use the **Dark mode** / **Light mode** button in the header of the web vault. The choice is stored in the current browser only. Until you choose, KeePort follows your system's light or dark setting. See [Web vault](Web-Vault#header).
