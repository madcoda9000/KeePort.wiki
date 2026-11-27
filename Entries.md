An entry holds one set of credentials: a title, username, password, website, notes and optionally a TOTP secret, custom fields, tags, an expiry date and attachments. This page explains how to create, edit and delete entries in the web vault. You need read-write access to change entries; with read access the form is read-only, but you can still view and copy everything. For opening a vault and using the entry table, see [Web vault](Web-Vault).

## Create an entry

1. Unlock the vault.
2. In the sidebar, select the folder the entry should go into. If **All entries**, a tag view, **Expired**, **Security** or the recycle bin is selected, the entry goes into the root folder.
3. Click **Add entry**. The form **New entry** opens.
4. Fill in the fields.
5. Click **Create entry**.

Your browser encrypts the vault and saves it. KeePort confirms with "Vault saved."

To bring many entries from another password manager such as Bitwarden, 1Password or your browser, use **Import / Export → Import entries…** instead (*since 0.24*). See [Import and export](Import-and-Export).

## Edit an entry

1. Double-click the entry in the table, or click its title.
2. Change the fields on the **Details** tab.
3. Click **Save entry**.

Each save keeps the previous state as a version in the entry's history. See [History and tags](History-and-Tags).

If you close the form without saving, your changes are discarded.

The top of the form shows when the entry was created and last modified.

![Entry form with TOTP](images/vault-entry.webp)

## Standard fields

| Field | Notes |
|---|---|
| **Title** | The name shown in the table. |
| **Username** | Copy it with **Copy username** at the bottom of the form. |
| **Password** | Masked. The eye button (**Show password** / **Hide password**) reveals it. The wand button opens the [password generator](Password-Generator). Copy it with **Copy password**. |
| **Website** | The address. **Open website** opens `http` and `https` addresses in a new tab. See also [Save the website icon](#save-the-website-icon). |
| **Notes** | Free text over several lines. |
| **Tags** | See [History and tags](History-and-Tags). |
| **TOTP secret** | See [TOTP](#totp-one-time-codes). |

## TOTP (one-time codes)

To set up two-factor codes for an entry:

1. Paste the secret into **TOTP secret**. You can use:
   - an `otpauth://` URI, as shown by many QR code readers, or
   - a Base32 secret, as shown by many sites under "enter the code manually".
2. Save the entry.

A Base32 secret is saved as an `otpauth` URI with 6 digits and a 30-second period. This way KeePass apps such as KeePass2Android and KeePassXC show it as TOTP.

While the form is open and the secret is valid, the current code is shown below the field with the seconds it remains valid. The code updates every second.

| Button | Copies |
|---|---|
| **Copy code** | The current code. |
| **Copy TOTP URI** | The full provisioning URI, including the secret. Use it to move the TOTP to another app. |

You can also copy the current code from the table without opening the entry. See [Web vault](Web-Vault#copy-username-password-or-totp-code).

## Custom fields

*Since 0.9.*

Entries can have more fields than the standard ones, for example the card number and PIN of a credit card or KeePassXC's additional attributes. They are listed under **Additional fields** (or ***template name* fields** for an entry created from a template).

- Protected fields are masked. Use the eye button to show them.
- Every field has a copy button.
- The search covers custom fields that are not protected.

### Add a custom field

1. Open the entry.
2. Click **Add field**.
3. Enter the **Field name** and the **Value**.
4. Tick **Protected (masked like a password)** if the value is secret.
5. Click **Add field**.
6. Click **Save entry**.

Field name rules:

- At most 255 characters.
- Not the name of a standard field (Title, UserName, Password, URL, Notes, otp), in any case.
- Not starting with `_etm_`, `KP2A_` or `@`. These names are reserved for KeePass apps.
- Unique within the entry, ignoring case.

### Edit or remove a custom field

- To change a value, type into the field and click **Save entry**.
- To remove a field, click its trash button (**Remove field**) and save. Fields that come from the entry's template cannot be removed.

Protection is set when you add a field. To change it, add the field again under a new name with the protection you want.

## Entries from KeePass2Android templates

*Since 0.9.*

KeePass2Android can store entry templates in the vault, for example credit card, ID card, Wi-Fi or membership. KeePort uses them the same way.

### Create an entry from a template

1. Click the arrow next to **Add entry**. The menu **New entry from template** lists the vault's templates.
2. Choose a template. The form **New *template name*** opens with the template's fields.
3. Fill in the fields and click **Create entry**.

The new entry is linked to its template and gets the template's icon, as in KeePass2Android.

The arrow only appears if the vault contains templates.

![Credit card entry created from a template](images/vault-card.webp)

### How template entries look

- The fields appear in the template's order, with the template's labels.
- Standard fields that the template does not use and that are empty are hidden. Click **Show all fields** to show them.
- Fields the template defines as protected stay protected, even while they are empty.
- The table shows a badge with the template name.

### The templates themselves

The template definitions are entries in the templates folder. They open read-only with the hint "This is a template for new entries. Edit templates in KeePass2Android." They are not part of **All entries**, the search or the security report. See [Folders and recycle bin](Folders-and-Recycle-Bin).

## Expiry date

*Since 0.9.*

1. Open the entry.
2. Choose a date in **Expires**, or click one of **in 1 / 3 / 6 / 12 months** below the field (*since 0.22*).
3. Save the entry.

To remove the expiry date, clear the field and save.

From that date on:

- the entry shows an **Expired** badge in the table,
- the sidebar shows the **Expired** view with all expired entries,
- the [security report](Security-Report) counts it under **Expired**.

KeePass apps show the entry as expired, too.

### Reminder before the expiry date

*Since 0.22.* Within 30 days before the expiry date (your choice under [Account settings → Vault](Account-Settings#vault-preferences), 0 turns it off):

- the entry shows an amber badge such as **Expires in 5 days**, **Expires tomorrow** or **Expires today**,
- the sidebar shows the **Expiring soon** view with all such entries,
- after unlocking, the notice says how many entries expire soon; **Show them** opens the view,
- the [security report](Security-Report) counts them under **Expiring soon**.

Expiry dates are read only in your browser; the server does not learn them.

## Attachments

- To add a file, use **Add attachment** in the **Attachments** section and choose the file. Each new file can be up to **10 MiB**. Save the entry to apply the change.
- An attachment's name must be unique within the entry. Remove the old attachment or rename the new file first.
- To download an attachment, click its download button (**Download attachment**).
- To remove an attachment, click its trash button, confirm **Remove**, then save the entry. Older versions in the entry history may still contain the attachment.

Attachments make the encrypted vault larger. Every person and app that syncs the vault downloads them.

## Icons

The table and the form show an icon for each entry:

1. If the vault contains an icon for the entry (for example a favicon that KeePassXC downloaded), KeePort shows it. *Since 0.11.*
2. Otherwise, if **Load website icons** is on in your [account settings](Account-Settings), your browser loads the site's favicon directly from the site.
3. Otherwise the entry list shows the first letter of the title on a coloured tile; the colour always stays the same for a title. *Since 0.15.* The entry form shows a key symbol.

### Save the website icon

*Since 0.14.*

You can store a site's icon in the vault, so KeePass2Android, KeePassXC and KeePassium show it too.

The **Save website icon** button appears next to **Website** when:

- **Load website icons** is on in your account settings,
- you have read-write access,
- the entry is already saved, and
- the website is a host name with a domain, not an IP address or a single name such as a router.

To save the icon:

1. Open the entry.
2. Click **Save website icon**.

The KeePort server downloads the icon once from the site and passes it to your browser. The server sees the host name for this, nothing else. Your browser converts it to a 32 × 32 PNG and saves it in the vault right away. If the vault already holds the same image, it is reused. KeePass apps show the icon after their next sync.

Administrators can turn this download off. See [Privacy and security](Privacy-and-Security).

## Share an entry

*Since 0.26.* **Share…** creates an encrypted link for someone without a KeePort account, if your administrator allows sharing. See [Sharing secrets](Sharing-Secrets).

## Delete an entry

*Since 0.11.*

1. Open the entry.
2. Click **Delete**.
3. Confirm **Move to recycle bin**.

The entry moves to the recycle bin, where you can restore it. Entries that are already in the recycle bin are deleted permanently, and so are all entries in vaults without a recycle bin. In that case the dialog says **Delete permanently**.

To delete several entries at once, select them in the table and click **Delete** in the selection bar. See [Folders and recycle bin](Folders-and-Recycle-Bin).
