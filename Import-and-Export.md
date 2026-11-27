*Since 0.24.*

You can move entries from another password manager into a KeePort vault, and download the entries of a vault as a CSV file. Both happen only in your browser after you unlocked the vault: the file you import or export is never sent to the server. The server receives the encrypted vault, as with every save.

Both functions are in the menu **Import / Export** above the entry list. It is there only while a vault is unlocked.

To bring a whole `.kdbx` file into KeePort, you do not need an import: an administrator uploads it under **Vault files** (see [First steps](First-Steps#upload-an-existing-vault)).

## Import entries

You need read-write access to the vault.

1. Export your data from the other password manager (see [Supported sources](#supported-sources)).
2. In KeePort, unlock the vault you want to import into. If you want the entries in an existing folder, open that folder in the sidebar first.
3. Click **Import / Export → Import entries…**.
4. Choose the export file under **Export file**. KeePort reads it and shows which source it recognized and how many entries it found, for example "Bitwarden (CSV) · 214 entries".
5. Check the options and the preview (see below).
6. Click **Import … entries**.

KeePort adds the entries and saves the vault at once. The new folder opens, and a summary says how many entries were imported and how many were skipped.

![Import dialog with preview](images/vault-import.webp)

**Delete the export file afterwards.** It contains all your passwords in plain text. Empty the trash of your computer as well.

### Options

| Option | Meaning |
|---|---|
| **Import into** | **New folder "Imported YYYY-MM-DD"** in the root folder (default), or **Current folder** if a folder is open in the sidebar. If a folder of that name exists, KeePort adds " (2)". |
| **Keep the folders from the file** | Folders of the source (Bitwarden folders, KeePassXC groups, Proton Pass vaults) are created below the chosen folder. Turn it off to put all entries directly into the chosen folder. |
| **Skip entries that already exist** | An entry counts as existing when an entry of the vault has the same website (host name, without `www.`) and the same username. Without a website, the title is compared. Recycle bin and templates are not counted. Below the option you see how many entries are affected. |

### Preview

The preview lists every entry of the file with folder, title, username, website and a status: **New**, **Skipped** or **Already exists** (when you import duplicates anyway). Passwords are never shown. You can search and sort the preview.

Records that cannot be imported are listed above the preview with their line in the file:

- a record without a title and without a website;
- a type KeePort cannot import from this source, for example a credit card in a Bitwarden CSV file (use the Bitwarden JSON export for cards).

An entry without a title gets the host name of its website as title, for example `github.com`.

### Supported sources

| Source | How to export | What is taken over |
|---|---|---|
| **Bitwarden** (CSV) | *Tools → Export vault*, format `.csv` | Logins and secure notes, folders, TOTP, custom fields, additional websites |
| **Bitwarden** (JSON) | *Tools → Export vault*, format `.json` (**not** "encrypted") | Like CSV, plus cards, identities and SSH keys as custom fields, hidden fields as protected fields, creation and change dates. Organization exports use the first collection as folder. |
| **1Password** | *File → Export*, format CSV | Title, website, username, password, notes, TOTP, tags |
| **Apple Passwords** | *File → Export All Passwords to File* | Title, website, username, password, notes, TOTP |
| **Chrome, Edge, Brave** | Password manager → *Export passwords* | Name, website, username, password, note |
| **Firefox** | *Passwords → ⋯ → Export passwords* | Website, username, password, dates; the title is the host name |
| **KeePassXC** | *Database → Export → CSV file* | Groups as folders (without the root group), TOTP, tags, dates. KeePort's own export uses this layout too. |
| **Proton Pass** | *Settings → Export*, format CSV | Logins, aliases and notes, vaults as folders, TOTP, dates. The e-mail address becomes the username when the username is empty, otherwise a custom field **E-mail**. |
| **Any other CSV file** | – | You choose what each column contains (see below). |

Encrypted exports cannot be read; export again without encryption. Files can be up to 20 MB and 10,000 entries; split larger exports.

Additional websites become custom fields **URL 2**, **URL 3** and so on. Custom field names that KeePort reserves (such as **Title** or **Notes**) get a number, for example **Notes (2)**.

### Other CSV files

If KeePort does not recognize the layout, it shows **Other CSV file** and a list of the columns. The first row must be the header. Commas, semicolons and tabs are recognized as separators.

KeePort assigns columns by their header, for example *name* or *title* → **Title**, *login* or *email* → **Username**, *website* → **URL**. For every column, choose what it contains: **Title**, **Username**, **Password**, **URL**, **Notes**, **Folder** (subfolders separated by `/`), **TOTP**, **Tags** (separated by commas or semicolons) or **Do not import**. Each content can be chosen for one column only. The preview follows your choice at once.

## Export entries

You can export with read access too: whoever can read a vault can already copy every password.

1. Unlock the vault. To export one folder, open it in the sidebar.
2. Click **Import / Export → Export entries…**.
3. Under **Entries**, choose **Whole vault** or the open folder **with subfolders**.
4. Click **Download … entries**.

The browser saves a file such as `keeport-family-2026-11-27.csv`.

![Export dialog](images/vault-export.webp)

The file uses the CSV layout of KeePassXC with the columns **Group, Title, Username, Password, URL, Notes, TOTP, Tags, Last Modified, Created**. KeePassXC, Bitwarden and KeePort can import it. Not included are the recycle bin, templates, custom fields, attachments and the history.

**Protect against formulas in spreadsheets:** turn this on if you want to open the file in Excel or LibreOffice. Values that start with `=`, `+`, `-` or `@` then get an apostrophe in front, so the spreadsheet does not run them as formulas. Passwords are never changed. Leave it off if you import the file into another password manager, because the apostrophes would end up in your entries.

**The file is not encrypted.** Anyone who gets it can read every password in it. Import it right away and delete it afterwards. Do not keep it in a synced or shared folder, and do not send it by e-mail.

## See also

- [Entries](Entries) – create and edit entries by hand.
- [Folders and recycle bin](Folders-and-Recycle-Bin) – move imported entries to other folders.
- [Privacy and security](Privacy-and-Security) – what the server can see.
