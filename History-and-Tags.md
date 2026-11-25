KeePass keeps earlier versions of every entry, and entries can carry tags. The web vault shows both. The **History** tab in the entry form lists all saved versions, lets you look at old values, restore a version or delete one. Tags group entries across folders; you filter by them in the sidebar or the table. Both use the KDBX format, so KeePass apps see the same history and tags.

## Entry history

*Since 0.12.*

### What a version is

A version is a saved copy of an entry as it was before a change. Each time an entry is saved, the previous state is added to its history. This happens:

- when you click **Save entry** in the web vault, even if nothing changed,
- when you add or remove tags with **Tags…**,
- when you restore a version,
- when a KeePass app changes the entry.

Moving an entry to another folder does not create a version.

### Open the history

1. Open the entry.
2. Click the **History** tab. The number in brackets is the count of saved versions.

![History tab of an entry](images/vault-history.webp)

The list shows the current state (badge **Current**) and all saved versions, newest first. Each item shows:

- when it was saved,
- what changed compared to the version before, by field name only, for example "Changed: Password, Website". Values never appear in this overview.
- "Oldest saved version · *title*" for the oldest version,
- "No visible changes" if the entry was saved without a change.

Changes are reported for the standard fields, TOTP, custom fields (by name), attachments, tags, the expiry date and the icon.

### Look at an old version

1. Click a version to expand it.
2. You see its title, username, password, website, notes, TOTP, custom fields, tags, expiry date and attachments.

Passwords, TOTP secrets and protected fields are masked. Use the eye button to show them and the copy button to copy any value. Attachments of old versions can be downloaded.

Users with read access can view and copy the history, too.

### Restore a version

1. Click **Restore** next to the version.
2. Read the confirmation and click **Restore version**.

The entry takes over the values of that version: fields, attachments, tags, icon and expiry date. The current state is first saved as a new version, so nothing is lost. The vault is saved right away, and the form switches back to **Details**.

### Delete a version

Use this, for example, to remove an old password from the history.

1. Click the trash button (**Delete version**) next to the version.
2. Click **Delete version**.

The version is removed for good, and the vault is saved right away. The current state cannot be deleted this way.

### How many versions a vault keeps

The text above the list tells you the limit of this vault, for example "This vault keeps up to 10 versions per entry; older ones are removed when the entry is saved." The limits are stored in the vault file:

| Limit | KeePass default |
|---|---|
| Versions per entry | 10 |
| Total history size per entry | 6 MiB |

When you save an entry, KeePort removes the oldest versions until both limits are met, as KeePass and KeePass2Android do. If a vault has no limit, the text says "This vault keeps all versions." KeePort has no setting for these limits; change them in a desktop KeePass app.

*Since 0.12. Earlier versions of the web vault never trimmed the history.*

## Tags

*Since 0.12.*

Tags are short labels such as "work" or "family". An entry can have several tags, and a tag can be used in any folder.

![Entries with tags in the table](images/vault-tags.webp)

### Add tags to an entry

1. Open the entry.
2. Type the tag into **Tags** (placeholder "Add a tag…").
3. Press **Enter**, a comma or a semicolon, or click **Add tag** (the plus button).
4. Click **Save entry**.

While you type, up to eight **Suggestions** from tags already used in the vault appear below the field. Click one to add it.

To remove a tag, click the × on its chip, or press **Backspace** in the empty field to remove the last tag. Then save the entry.

Tag rules:

- At most 64 characters. Spaces at the start and end are removed.
- No commas, semicolons or colons. KeePass uses these characters to separate tags.
- Each tag only once per entry, ignoring case.

### Filter by tag

You have two ways:

- In the sidebar, click a tag under **Tags**. The number next to it is the count of entries with that tag.
- In the table, click a tag below an entry's title.

The table then shows **Tag: *name*** with all entries that have this tag, in all folders. Upper and lower case are ignored. The table shows up to three tags per entry; hover over "+*n*" to see the others.

Entry templates and entries in the recycle bin are not counted in the sidebar tags list.

### Add or remove tags on several entries

1. Select the entries with their checkboxes.
2. Click **Tags…** in the selection bar. The dialog **Tags for *n* entries** opens.
3. Under **Add tags**, enter the tags to add to all selected entries.
4. Under **Remove tags**, tick the tags to remove. Each tag shows on how many of the selected entries it is set, for example "(2 of 5)".
5. Click **Apply**.

The vault is saved right away. Each entry that changed keeps its previous state as a version in the history.

## Compatibility with KeePass apps

- The history is the standard KDBX entry history. Versions created by the web vault appear in KeePass apps, and versions created by apps appear in the web vault.
- Restoring a version works like in KeePass: the current state becomes a version first.
- Deleted versions stay deleted when KeePass apps merge the vault.
- Tags are stored in the KDBX tags field. KeePass2Android, KeePassXC and KeePassium show them.

See also [KeePass apps](KeePass-Apps).
