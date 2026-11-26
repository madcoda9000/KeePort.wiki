The security report checks the passwords of the unlocked vault for common problems: weak, reused, old and empty passwords, expired entries and, if you turn it on, passwords found in known data breaches. Everything is computed in your browser from the decrypted vault. Nothing is stored and nothing is sent to the KeePort server. Only the optional breach check contacts an outside service, and it never sends a password.

*Since 0.13. Breach check since 0.14.*

## Open the report

1. Unlock the vault.
2. Click **Security** in the sidebar. The number next to it is the count of entries with at least one finding.

![Security report](images/vault-security.webp)

The report shows six tiles. Each tile shows the number of affected entries. A red icon means there are findings, a green icon means none.

## Filter by a check

- Click a tile to list only the entries with that finding.
- Click the same tile again to list all entries with any finding.

If no entry has a finding, the table says "No findings. Well done!"

You can open, edit and fix the entries directly from this list. The report updates after each save.

## The checks

| Tile | Description in the tile | What counts |
|---|---|---|
| **Weak** | Short, common or patterned passwords | The estimated strength is below 60 bits, or the password is based on a common password. |
| **Reused** | The same password in several entries | Two or more entries have exactly the same password. |
| **Old** | Password not changed for over a year | The current password was set more than 365 days ago. |
| **Empty** | Username but no password | The entry has a username but no password. |
| **Expired** | Expiry date has passed | The entry's expiry date is today or earlier. |
| **Expiring soon** | Expires within your reminder period | *Since 0.22.* The expiry date is within the days set under [Account settings](Account-Settings#vault-preferences) (30 by default). |
| **Breached** | Found in known data breaches | Have I Been Pwned knows the password from a data breach. Only with the opt-in breach check. |

The report only looks at regular entries. Entry templates and entries in the recycle bin are left out. Entries without a password only count for **Empty** (if they have a username) and **Expired**.

### How weak passwords are found

The strength estimate runs in your browser with a list that is built into KeePort. It:

- counts which kinds of characters a password uses (lower case, upper case, digits, symbols, other characters),
- gives little credit to repeated characters (`aaa`), sequences (`abc`, `321`) and keyboard rows (`qwerty`, `asdf`, `qwertz`),
- gives little credit to years from 1900 to 2099,
- compares the password with the 1000 most common passwords, also with simple substitutions such as `P@ssw0rd` and with digits or symbols appended.

A password based on a common password always counts as weak. The estimate reliably finds weak passwords; a high value is no guarantee that a password is strong.

### How the age of a password is found

KeePort uses the entry history to find when the current password was set. Changes to other fields, for example the notes, do not reset the age. If the history has no version with a different password, the entry's creation date is used. See [History and tags](History-and-Tags).

## Warnings in the entry table

The **Password** column shows a warning sign next to passwords with a finding. Hover over it, or focus it with the keyboard, to see the reason:

- "Weak password"
- "Used in *n* entries"
- "Found in data breaches (*n* times)"

## Breach check with Have I Been Pwned

*Since 0.14.*

The breach check is off by default. While it is off, the **Breached** tile shows **Off**, and the report says "The check against known data breaches (Have I Been Pwned) is off." with a link **Turn it on in your profile**.

### Turn it on

1. Click **Profile** in the sidebar, or the link **Turn it on in your profile** in the report.
2. Tick **Check passwords against Have I Been Pwned**.
3. Click **Save preferences**.

See [Account settings](Account-Settings).

### When it runs

- The check runs when you open the security report. While it runs, the **Breached** tile shows the progress, for example "12/40".
- Passwords that were already checked since you unlocked the vault are not checked again.
- Click **Check again** below the tiles to check all passwords again.
- Until the check has finished, the **Breached** tile shows "–".
- If the service cannot be reached, the report says "The breach check failed:" with the reason. The other checks still work.

### What leaves your browser (k-anonymity)

The check uses the range API of Have I Been Pwned at `api.pwnedpasswords.com`. Your password itself never leaves the browser:

1. Your browser computes the SHA-1 hash of each password. The hash has 40 hexadecimal characters.
2. It sends only the **first 5 characters** of the hash to the service.
3. The service returns all hash endings it knows that start with these 5 characters, each with a count.
4. Your browser compares the rest of the hash locally and reads the count.

Additional protections:

- The request asks for **padding**: the service adds fake entries to each answer, so the size of the answer does not reveal anything either.
- No cookies and no referrer are sent.
- Each 5-character prefix is requested only once, even if several passwords share it.
- The results are kept only in the open browser tab and discarded when the vault locks.

The service sees your IP address and the 5-character prefixes. It cannot tell which password you have. The KeePort server is not involved. See [Privacy and security](Privacy-and-Security).

## Act on the findings

| Finding | What to do |
|---|---|
| Weak, Breached | Change the password on the website, then generate a new one with the [password generator](Password-Generator) and save the entry. |
| Reused | Give each account its own password. |
| Old | Change the password if the account is important. |
| Empty | Add the password, or remove the username if the entry needs none. |
| Expired | Change the password and set a new expiry date, or clear the date. See [Entries](Entries#expiry-date). |
| Expiring soon | Plan the change, e.g. order a new card; then set a new date with **in 12 months**. |

After you change a password, the old one stays in the entry history. To remove it from there, delete the old version. See [History and tags](History-and-Tags#delete-a-version).
