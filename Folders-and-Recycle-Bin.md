A vault organises its entries in folders, which KeePass calls groups. The web vault shows the folder tree of the unlocked vault in the sidebar. With read-write access you create, rename and delete folders, move entries between them and restore entries from the recycle bin. Every change is saved to the server right away. KeePass apps take over the changes when they sync.

## The folder tree

*Since 0.7.*

While a vault is unlocked, the sidebar shows its folders under **Folders · *vault name***.

- Click a folder to show the entries directly in it. Entries in subfolders are not included.
- The number next to a folder is the count of entries directly in it.
- Click the arrow in front of a folder to collapse or expand its subfolders.
- **All entries** shows the entries of all folders.
- The search always covers all folders. See [Web vault](Web-Vault#search-entries).

Special folders:

| Folder | Icon | Notes |
|---|---|---|
| Root folder | Folder | The top folder of the vault. It cannot be renamed or deleted. |
| Templates folder | Template icon | Holds KeePass2Android entry templates. See [Entries](Entries#entries-from-keepass2android-templates). |
| Recycle bin | Trash can | Always the last folder. It cannot be renamed or deleted, and no folders can be created in it. |

## Create a folder

1. Select the folder that should contain the new folder.
2. Click the **New folder** button (folder with a plus sign) next to the heading **Folders · *vault name***. Its tooltip shows where the folder will be created.
3. Enter the **Folder name**.
4. Click **Create folder**.

If **All entries**, a view or the recycle bin is selected, the new folder is created in the root folder.

To create a subfolder of any folder directly:

1. Hover over the folder and click its **…** button.
2. Choose **New subfolder**.
3. Enter the name and click **Create folder**.

The new folder is selected after it is created.

Folder name rules:

- Not empty and at most 255 characters.
- Unique within the parent folder, ignoring case.

## Rename a folder

1. Hover over the folder and click its **…** button.
2. Choose **Rename**.
3. Enter the new **Folder name**.
4. Click **Rename folder**.

KeePass apps show the new name after their next sync.

## Delete a folder

Only empty folders can be deleted. Move or delete the entries and subfolders first.

1. Hover over the folder and click its **…** button.
2. Choose **Delete**. If the menu item is greyed out, it tells you why (for example "Only empty folders can be deleted.").
3. Confirm **Delete folder**.

The folder is removed permanently, not moved to the recycle bin. KeePass apps remove it too when they sync.

## Move entries

![Move entries dialog](images/vault-move.webp)

To move one or several entries to another folder:

1. Tick the checkbox in front of each entry.
   - The checkbox in the table header selects all entries on the current page.
   - When the whole page is selected, **Select all *n* results** selects every entry in the current view or search.
2. In the selection bar, click **Move to…**.
3. Choose the destination folder. If all selected entries are in the same folder, that folder is marked **current folder** and cannot be chosen.
4. Click **Move here**.

KeePort confirms how many entries it moved. Moving does not add a version to the entry history.

The selection bar also offers **Tags…** (see [History and tags](History-and-Tags)), **Delete** and **Clear selection**. The selection is cleared when you switch to another folder or view.

## Delete entries

*Since 0.11.*

1. Select the entries with their checkboxes.
2. Click **Delete** in the selection bar.
3. Confirm **Move to recycle bin**.

You can also delete a single entry from its form. See [Entries](Entries#delete-an-entry).

What happens depends on where the entries are:

| Situation | Result |
|---|---|
| Entry outside the recycle bin | Moves to the recycle bin. |
| Entry already in the recycle bin | Deleted permanently. |
| Vault has the recycle bin turned off | Deleted permanently. |

If all selected entries would be deleted permanently, the dialog says **Delete permanently**. Permanently deleted entries are removed from KeePass apps when they sync. If the vault uses a recycle bin but does not have one yet, KeePort creates it.

## The recycle bin

![Recycle bin](images/vault-recycle-bin.webp)

Select the recycle bin in the folder tree to see the deleted entries. Entries in the recycle bin:

- are not part of **All entries**, its count, the tags list, the **Expired** view or the [security report](Security-Report),
- are only found by the search while the recycle bin is selected.

### Restore entries

The recycle bin is not a destination for **Move to…**. To restore entries, move them out of it:

1. Select the recycle bin.
2. Tick the entries you want back.
3. Click **Move to…**, choose a folder and click **Move here**.

### Empty the recycle bin

1. Select the recycle bin.
2. Click **Empty recycle bin** above the table. The button only appears while the recycle bin contains entries.
3. Confirm **Empty recycle bin**.

All entries and folders in the recycle bin are deleted permanently. KeePass apps remove them too when they sync. This cannot be undone.

## The templates folder

*Since 0.7.1.*

KeePass2Android keeps its entry templates in a templates folder. These templates are not real credentials, so KeePort treats them like KeePass apps do:

- They are not shown in **All entries** and not counted there.
- They are not found by the search, unless the templates folder is selected.
- They are left out of the tags list, the **Expired** view and the security report.

Select the templates folder to see them. Template entries open read-only. To use a template, see [Entries](Entries#create-an-entry-from-a-template).

## If saving a folder change fails

Folder changes, moves and deletions are saved immediately. If saving fails, for example because a KeePass app saved the vault in the meantime, KeePort reloads the vault from the last saved version and says that your change was not saved. Click **Reload** and try again. See [Web vault](Web-Vault#when-someone-else-saved-first-save-conflicts).
