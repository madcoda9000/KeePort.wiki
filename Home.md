KeePort is a self-hosted server for KeePass (KDBX) files. It keeps your `.kdbx` files in one place on your own NAS or server, opens them in any modern browser, syncs them to KeePass apps on your phone via WebDAV, and lets you share each vault with other people as read only or read and write. This manual describes the current release of KeePort. Newer features are marked with "*Since x.y.*", so you can tell whether your installation already has them.

> **Language:** this manual is in English and uses the English names of menus and buttons. KeePort itself can also be used in German and French (*since 0.17*): choose the language on the sign-in page or under **Profile → Language**. See [Account settings](Account-Settings#language).

![KeePort web vault with an unlocked vault](images/vault-entries.webp)

## What KeePort is

KeePort runs as a single Docker container. It has three parts:

| Part | Address | Used by |
|---|---|---|
| Web vault | `https://<your vault host>/` | Users. Open, search, edit and save vaults in the browser. |
| WebDAV | `https://<your vault host>/webdav` | KeePass apps such as KeePass2Android and KeePassium. |
| Admin console | `https://<host>:8081/admin` | Administrators. Manage vault files, users, permissions and app passwords. Reachable only on the separate admin port. |

## Who it is for

- Families who want to share some vaults and keep others private.
- Small teams that already use KeePass and need a common place for their files.
- Anyone who wants to use KeePass files in the browser and on the phone without a cloud service.

## Zero-knowledge in short

The server stores your vaults only as encrypted files. It never receives a master password or a key file. Decryption, editing and re-encryption happen only in your browser or in your KeePass app. An administrator can manage files and access, but cannot read what is inside a vault. Details: [Privacy and security](Privacy-and-Security).

## Where to start

### If you run the server

1. [Installation and updates](Installation-and-Updates) – install KeePort on Synology, QNAP or Linux, set up HTTPS, update and back up.
2. [First steps](First-Steps) – create the first administrator, users and vaults, and grant access.
3. [Admin console](Admin-Console) – every page of the admin console explained.
4. [Backup and restore](Backup-and-Restore) – encrypted daily backups and the restore wizard (*since 0.33*).
5. [Container log](Container-Log) – what KeePort writes to the container log, error IDs and fail2ban (*since 0.34*).

### If you use the vaults

1. [Web vault](Web-Vault) – sign in and unlock a vault in the browser.
2. [Entries](Entries) – view, copy, add and edit entries.
3. [Folders and recycle bin](Folders-and-Recycle-Bin) – organise entries and restore deleted ones.
4. [History and tags](History-and-Tags) – earlier versions of an entry and tags.
5. [Password generator](Password-Generator) – random passwords and passphrases.
6. [Security report](Security-Report) – weak, reused, old and breached passwords.
7. [Import and export](Import-and-Export) – move entries from another password manager, download a vault as CSV.
8. [Keyboard shortcuts](Keyboard-Shortcuts) – work without the mouse, and the command palette.
9. [Sharing secrets](Sharing-Secrets) – send an entry to someone without an account through an encrypted link.
10. [Account settings](Account-Settings) – your password, auto-lock, clipboard and other preferences.
11. [KeePass apps](KeePass-Apps) – connect KeePass2Android and KeePassium via WebDAV.

### Background and help

- [Privacy and security](Privacy-and-Security) – what the server can see and which outside connections exist.
- [FAQ and troubleshooting](FAQ-and-Troubleshooting) – common questions and error messages.

## More information

- [README](https://github.com/madcoda9000/KeePort#readme)
- [Deployment guide](https://github.com/madcoda9000/KeePort/blob/main/docs/DEPLOYMENT.md)
- [Changelog](https://github.com/madcoda9000/KeePort/blob/main/CHANGELOG.md)
- [Issue tracker](https://github.com/madcoda9000/KeePort/issues)

KeePort is in beta. Keep regular backups of your `.kdbx` files and of the `/data` folder.
