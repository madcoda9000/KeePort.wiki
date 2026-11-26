The account settings hold the preferences of your KeePort account: your contact email address, how the web vault behaves (auto-lock, clipboard clearing, website icons, breach check) and your account password. The settings are stored on the server for your account, so they apply in every browser you sign in with. They never contain anything from inside a vault.

## Open the account settings

1. Sign in to the web vault.
2. Click **Profile** at the bottom of the sidebar.

The dialog **Account settings** opens. It has three sections, each with its own save button. Only the section whose button you click is saved.

![Account settings](images/vault-account-settings.webp)

## Contact information

| Option | What it does |
|---|---|
| **Email address** | Your contact address. It is shown below your username in the sidebar. The field is required and must be a valid email address. |

Click **Save email address** to save it.

## Vault preferences

| Option | What it does | Default |
|---|---|---|
| **Auto-lock delay (minutes)** | How long the vault stays unlocked after you leave the KeePort tab, for example by switching to another tab. If you come back earlier, the timer stops. Allowed: 1 to 1440 minutes. | 5 |
| **Clear clipboard after (seconds)** | Copied passwords, usernames, codes and field values are removed from the clipboard after this time. 0 turns clearing off. Allowed: 0 to 600 seconds. *Since 0.11.* | 30 |
| **Load website icons** | Shows the favicon of each entry's website in the table and the form. *Since 0.11.* | Off |
| **Check passwords against Have I Been Pwned** | Adds the breach check to the [security report](Security-Report). *Since 0.14.* | Off |

Click **Save preferences** to save them.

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

## Recent sign-ins

*Since 0.16.*

At the bottom of the account settings, **Recent sign-ins** lists the last 20 sign-in attempts on your account, newest first: successful ones with a green check, failed ones with a red cross, each with time, browser and IP address.

If you see a sign-in that was not you, change your account password right away and tell your administrator. Failed attempts alone usually mean someone mistyped or tried your username; the [rate limits](Admin-Console#rate-limits) slow down guessing.

## Colour theme

The colour theme is not part of the account settings. Use the **Dark mode** / **Light mode** button in the header of the web vault. The choice is stored in the current browser only. Until you choose, KeePort follows your system's light or dark setting. See [Web vault](Web-Vault#header).
