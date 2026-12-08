The web vault is the browser part of KeePort. You sign in with your KeePort account, choose one of the vault files shared with you and unlock it with its master password or key file. KeePort downloads the encrypted file and decrypts it only in your browser. When you save, your browser encrypts the vault again and uploads the encrypted file. The server never sees your master password, your key file or the content of your entries. This page explains how to open a vault, find your way around and what happens when two people save at the same time.

## Requirements

- A KeePort account. Your administrator creates it (see [First steps](First-Steps)).
- At least one vault that an administrator shared with you, with read or read-write access.
- A modern browser and an HTTPS address. Decryption needs the browser's crypto functions, which browsers only offer over HTTPS or on `http://localhost`. On an insecure address KeePort shows **Secure connection required**, and you cannot unlock a vault.

## Sign in

1. Open the address of your KeePort web vault.
2. Enter your **Username** and **Password**.
3. Click **Sign in**.

This is your KeePort account password, not the master password of a vault. To change it, see [Account settings](Account-Settings).

### Too many sign-in attempts

*Since 0.30.* After too many sign-in attempts from your device or network within a minute (10 by default), KeePort pauses signing in for a short time to protect accounts against guessed passwords. Instead of the form you then see a card with a countdown. When it ends, the sign-in opens again by itself, with your username still filled in. This also applies to two-factor sign-in and **Forgot password?**. If it happens often although you did not mistype, let your administrator know – see [the FAQ](FAQ-and-Troubleshooting#too-many-sign-in-attempts-or-too-many-requests-wait-and-try-again).

### Sign in with a passkey

*Since 0.21.* If you added a [passkey](Account-Settings#passkeys), click **Sign in with a passkey** instead and confirm with your fingerprint, face, device PIN or security key. You need neither username nor password.

### Two-factor sign-in

*Since 0.20.* If your account uses [two-factor sign-in](Account-Settings#two-factor-sign-in), KeePort then asks for a passkey (**Continue with passkey**, *since 0.21*) or a 6-digit code:

- enter the code from your authenticator app and click **Sign in**, or
- click **Send a code by e-mail instead** (if you turned on codes by e-mail), **Send code**, and enter the code from the e-mail (valid for 10 minutes), or
- click **Use a recovery code** and enter one of your recovery codes.

After five wrong codes, or after 10 minutes, start again with your password.

![Two-factor sign-in](images/vault-2fa-sign-in.webp)

### Forgot password?

*Since 0.19.* If your administrator has set up e-mail and your address is [confirmed](Account-Settings#confirm-your-e-mail-address):

1. Click **Forgot password?** below the sign-in form.
2. Enter your username or e-mail address and click **Send link**.
3. Open the link in the e-mail (valid for 30 minutes, works once) and choose a new password.

KeePort always shows the same answer, whether an account matches or not. If your account uses an authenticator app, the page also asks for a code from it or a recovery code (*since 0.20*). Resetting signs you out everywhere. Your vaults' master passwords do not change. Administrator accounts cannot be reset by e-mail; another administrator sets a new password.

### Invitation link

*Since 0.19.* If an administrator invited you, the e-mail contains a link (valid for 48 hours). Open it, choose your password, then sign in. Your e-mail address counts as confirmed.

### Notice about a new version

*Since 0.29.* When a new KeePort version is out, the web vault says so after you sign in, unless your administrator turned this off. On a computer it is a window, on a phone a card at the top of the page. **What's new** opens the release page on GitHub; your administrator installs the update. **Remind me in 7 days** hides the notice in this browser for seven days. Releases with security fixes are marked in red – let your administrator know.

## Choose a vault file

After signing in, the sidebar lists your vaults under **Shared vaults**.

![Vault file list after sign-in](images/vault-files.webp)

- If the list is empty, KeePort shows **No shared vaults yet**. Vaults appear after an administrator grants you access.
- Click a vault to select it. The unlock form opens.
- The vault that is currently unlocked is highlighted in green with an open lock.
- Selecting another vault locks the open one first. Only one vault is unlocked at a time.

## Unlock a vault

![Unlock form](images/vault-unlock.webp)

1. Select the vault in **Shared vaults**.
2. Enter the **Master password**, choose a **Key file**, or both, depending on how the vault is protected.
3. Click **Unlock vault**.

KeePort confirms with "Unlocked *name*. Data stays in this browser only." If the password or key file is wrong, you see an error and can try again. The master password and key file never leave your browser.

## The layout

![Entry table of an unlocked vault](images/vault-entries.webp)

### Header

| Element | What it does |
|---|---|
| Sidebar button | Shows or hides the sidebar. On small screens the sidebar opens as a panel. |
| **Dark mode** / **Light mode** | Switches the colour theme. The choice is stored in this browser. |
| **Sign out** | Locks the vault and ends your session. |

### Sidebar

While a vault is unlocked, the sidebar shows its folder tree below **Shared vaults**, under the heading **Folders · *vault name***.

| Item | Shows |
|---|---|
| **All entries** | Every entry in all folders, except entry templates and the recycle bin. The number is the count of these entries. |
| **Expired** | Entries whose expiry date has passed. Only shown while at least one entry has expired. |
| **Expiring soon** | *Since 0.22.* Entries expiring within your reminder period (30 days by default). Only shown while there are some. See [Entries](Entries#reminder-before-the-expiry-date). |
| **Security** | The [security report](Security-Report). The number is the count of entries with at least one finding. |
| Folders | The folders (KDBX groups) of the vault. The number is the count of entries directly in that folder. See [Folders and recycle bin](Folders-and-Recycle-Bin). |
| Recycle bin | Deleted entries. Always the last folder. |
| **Tags** | All tags used in the vault, with their counts. Only shown if the vault has tags. See [History and tags](History-and-Tags). |

At the bottom of the sidebar you see your username, your email address and the **Profile** button, which opens the [account settings](Account-Settings).

### Vault summary

Above the table, three cards show **Entries** (the count from **All entries**), **Vault size** (size of the encrypted file) and **Last updated** with the revision number. A badge next to the vault name shows **Read-write**, **Read-only** or **Locked**.

### Entry table

The table title shows the current view, for example **All entries**, a folder name, **Tag: *name***, **Expired entries** or **Security report**. Next to it are the buttons **Reload**, **Lock vault** and **Add entry**.

Each row shows:

- The entry's icon, title and folder path. Badges mark expired entries (**Expired**), entries expiring soon (for example **Expires in 5 days**, *since 0.22*) and entries created from a template (the template name).
- Up to three tags. More tags are shown as "+*n*". Each tag has its own fixed colour, in the list, in the sidebar and in the entry form. *Since 0.15.*
- The optional columns **Username**, **Password**, **TOTP**, **Modified** and **Website**.

A warning sign next to the password means the password is weak, used in several entries or found in data breaches. Hover over it to see which. See [Security report](Security-Report).

To sort, click a column header. Click again to reverse the order. Below the table you choose **Rows per page** (10, 20 or 50) and move between pages.

On narrow screens some columns are hidden automatically: **Password** and **TOTP** on phones, **Website** on small tablets, **Modified** below desktop width.

## Search entries

1. Type into **Search all folders** above the table.
2. The table updates while you type.

The search always covers all folders, no matter which folder, tag or view is selected. It looks at:

- title, username, website and notes,
- the folder path and the template name,
- tags,
- custom fields that are not protected.

It never searches passwords, TOTP secrets or protected custom fields. Entry templates and entries in the recycle bin are only found while that folder is selected.

## Choose columns

*Since 0.14.*

![Columns menu](images/vault-columns.webp)

1. Click **Columns** next to the search field.
2. Tick or untick **Username**, **Password**, **TOTP**, **Modified** and **Website**. The menu stays open, so you can change several columns.
3. Click outside the menu to close it.

The title column is always shown. Your choice is stored in this browser only. In a private window or with blocked site data it lasts until you reload the page.

## Copy username, password or TOTP code

*Since 0.11.*

The table has copy buttons, so you do not need to open an entry:

| Column | Button | Copies |
|---|---|---|
| **Username** | **Copy username** | The username. |
| **Password** | **Copy password** | The password. The table never shows it, only dots. |
| **TOTP** | **Copy TOTP code** | The current one-time code, calculated at the moment you click. |

A check mark confirms the copy, and a message tells you when the clipboard is cleared (after 30 seconds by default). The **TOTP** column shows a green check if TOTP is set up for the entry.

To change or turn off clipboard clearing, see [Account settings](Account-Settings).

## Open an entry

- **Double-click** a row to open the entry. *Since 0.13.*
- Or click the entry's title. When you point at it, the mouse pointer turns into a hand and the title is underlined. *Since 0.14.3.*

A single click on a row only marks it. Buttons, links and checkboxes in the row work as usual. The entry opens in a panel on the right. See [Entries](Entries).

With the keyboard: **↓** / **↑** move the mark, **Enter** opens the marked entry, **U**, **P** and **T** copy its username, password or TOTP code. See [Keyboard shortcuts](Keyboard-Shortcuts). *Since 0.25.*

## Open a website

If an entry's website is an `http` or `https` address, the **Website** column shows an **Open website** button. It opens the site in a new tab. The entry form has the same button next to the **Website** field. *Since 0.11.*

## Reload the vault

*Since 0.8.*

Click **Reload** to load the latest version of the open vault from the server, for example after KeePass2Android or KeePassium synced a change.

- You do not need to enter the master password again.
- The selected folder stays selected, and selected entries stay selected if they still exist.
- If nothing changed, KeePort says "The vault is already up to date."
- If the vault on the server now uses a different master password or key file, the open vault stays as it is. KeePort asks you to lock the vault and unlock it again.

## Read-only vaults

If you have read access only, the badge shows **Read-only**. You can:

- browse, search and open entries,
- copy usernames, passwords, TOTP codes and field values,
- download attachments,
- view the entry history and the security report.

You cannot add, edit, move or delete entries, and you cannot change folders or tags. The checkboxes, **Add entry** and the folder actions are not shown. The entry form says "You can view and copy this entry, but you cannot edit it."

## Lock the vault or sign out

| Action | How | Effect |
|---|---|---|
| Lock | Click **Lock vault**, or press **Shift+L** (*since 0.25*). | The decrypted data is discarded from this browser tab. You stay signed in and can unlock again. |
| Auto-lock | Do not use the vault — in another tab or in front of you. | After the auto-lock delay (5 minutes by default) without a key, click, touch or scroll in the KeePort tab, the vault locks. *Since 0.35.2* also while the tab is in front; before, only in the background. A computer that wakes from sleep after the delay locks at once. |
| Sign out | Click **Sign out** in the header. | The vault is locked and your session ends. |

When the vault locks, a copied value that is still waiting to be cleared is removed from the clipboard. The auto-lock delay is set in the [account settings](Account-Settings).

## When someone else saved first (save conflicts)

Several people and apps can work with the same vault. KeePort only accepts a save if your browser started from the latest version on the server.

If another app or person saved the vault after you opened it, your save is rejected. You see a message like:

> The vault changed on the server. Your submitted version was saved as a conflict copy for an administrator. Close and reopen the vault to load the latest version.

What this means:

- Your change is **not** in the vault. The server kept your version as a conflict copy, which only an administrator can see (see [Admin console](Admin-Console)).
- After a failed entry save, the entry form still shows your edits. After a failed folder change, move, delete or tag change, KeePort reloads the vault from the last saved version, so you never see changes that are not on the server.

To continue:

1. If you want to keep your edits, copy them from the entry form first, for example into a text editor.
2. Click **Reload**, or lock the vault and unlock it again.
3. Make your change again on the latest version and save.

To avoid conflicts, click **Reload** before larger changes if KeePass apps also use the vault. See also [KeePass apps](KeePass-Apps) and [FAQ and troubleshooting](FAQ-and-Troubleshooting).
