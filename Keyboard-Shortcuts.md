*Since 0.25.*

The web vault and the admin console can be used with the keyboard. Press **?** to see all shortcuts.

Single keys such as **P** work only while the cursor is **not** in an input field, so typing is never affected. To leave an input field, click an empty area of the page. On a Mac, use **⌘** instead of **Ctrl**; the overview shows the keys of your system.

The letters are the same in every language.

![Keyboard shortcut overview](images/vault-shortcuts.webp)

## Web vault

### General

| Keys | Action |
|---|---|
| **?** | Show the shortcut overview. |
| **/** | Put the cursor into the search box. |
| **Esc** | Close a dialog. In the list: empty the search box, then clear the selection, then remove the mark. |
| **Ctrl+K** (⌘K) | Open the [command palette](#command-palette). |

### Entry list

A single click on a row marks it (it is highlighted). The arrow keys move the mark.

| Keys | Action |
|---|---|
| **↓** or **J** | Mark the next entry. At the end of a page the next page opens. |
| **↑** or **K** | Mark the previous entry. |
| **Enter** | Open the marked entry. |
| **Space** | Select or deselect the marked entry (its checkbox), for example to move several entries. |
| **N** | New entry. |
| **Del** | Move the selected entries – or, without a selection, the marked entry – to the recycle bin. KeePort asks first. |

**Space**, **N** and **Del** need read-write access.

### Marked or open entry

These keys work on the marked entry in the list, or on the entry that is open in the panel on the right.

| Keys | Action |
|---|---|
| **U** | Copy the username. |
| **P** | Copy the password. |
| **T** | Copy the current TOTP code. |
| **O** | Open the website in a new tab. |
| **Ctrl+S** (⌘S) | Save the open entry. This also works while the cursor is in a field. |

Copying works like the copy buttons: a message confirms it, and the clipboard is cleared after the time set in the [account settings](Account-Settings#clipboard-clearing).

### Vault

| Keys | Action |
|---|---|
| **Shift+L** | Lock the vault. |

## Command palette

Press **Ctrl+K** (⌘K on a Mac) and start typing. The palette finds:

- **Entries** – by title, username, website, notes, folder and tags, like the search box. **Enter** opens the entry.
- **Folders** – **Enter** shows the folder.
- **Actions** – new entry, all entries, security report, reload, import, export, lock vault, account settings, keyboard shortcuts and switching between dark and light mode.

Use **↑** and **↓** to choose, **Esc** to close. The search runs in your browser only.

![Command palette](images/vault-command-palette.webp)

## Admin console

| Keys | Action |
|---|---|
| **?** | Show the shortcut overview. |
| **/** | Put the cursor into the search box of the page. |
| **Esc** | Close a dialog, or empty the search box. |
| **G** then **D** | Dashboard |
| **G** then **V** | Vault files |
| **G** then **U** | Users |
| **G** then **W** | WebDAV credentials |
| **G** then **S** | Settings |
| **G** then **L** | Audit log |

Press the second key within one second.

## Turn the shortcuts off

The shortcuts are on by default. If they get in the way – for example with voice control or a screen reader – turn them off in the [account settings](Account-Settings#keyboard-shortcuts) under **Account → Keyboard shortcuts**. The setting is stored on your account and applies to the web vault and, for administrators, to the admin console.

While the shortcuts are off, the hint "Press ? for keyboard shortcuts" in the sidebar is hidden as well.

## See also

- [Using the web vault](Web-Vault)
- [Entries](Entries)
- [Account settings](Account-Settings)
