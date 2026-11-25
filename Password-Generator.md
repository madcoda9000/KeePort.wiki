The password generator creates random passwords or passphrases for an entry. It runs entirely in your browser and uses the browser's cryptographic random source. Nothing is sent to the server. You choose between a password made of characters and a passphrase made of words, adjust the options and put the result into the entry's password field.

*Since 0.11. Passphrases since 0.13.*

## Open the generator

1. Open an entry, or click **Add entry**.
2. Click the wand button (**Generate password**) next to the **Password** field.

The dialog **Generate password** opens with a new password. The button is only shown if you have read-write access.

![Password generator](images/vault-generator.webp)

## Use a generated password

1. Adjust the options until you like the result. Click the refresh button (**Generate another**) for a new one with the same options.
2. Click **Use password** (or **Use passphrase**).
3. The value is put into the **Password** field and shown in plain text, so you can check it.
4. Click **Save entry** or **Create entry**.

The password is only saved when you save the entry.

## Characters or words

Choose the mode with the tabs at the top of the dialog.

| Mode | What you get | Good for |
|---|---|---|
| **Password** | Random characters | Sites and apps where you never type the password yourself. |
| **Passphrase** | Random words joined by a separator | Passwords you have to type or remember, such as a computer login. |

## Password options

| Option | Values | Default |
|---|---|---|
| **Length** | 8 to 64 characters (slider) | 20 |
| **Lowercase (a–z)** | On or off | On |
| **Uppercase (A–Z)** | On or off | On |
| **Digits (0–9)** | On or off | On |
| **Symbols (!#$…)** | On or off | On |
| **Avoid look-alikes (I, l, 1, O, 0)** | Leaves out characters that are easy to confuse: I, l, 1, O, 0 and o | Off |

Notes:

- At least one character group must stay on. The last active group cannot be turned off.
- Every chosen group appears at least once in the password.
- The symbols used are `!#$%&()*+,-./:;<=>?@[]^_{|}~`.
- Every change of an option generates a new password.

## Passphrase options

| Option | Values | Default |
|---|---|---|
| **Words** | 4 to 10 (slider) | 6 |
| **Separator** | **Hyphen (-)**, **Space**, **Dot (.)**, **Underscore (_)**, **None** | Hyphen |
| **Capitalize words** | Starts every word with a capital letter | Off |
| **Add a number** | Adds one digit to the end of one random word | Off |

The words come from the EFF Large Wordlist (7,776 words). The list is loaded the first time you switch to **Passphrase**. If it cannot be loaded, reload the page and try again.

## Strength

The badge next to **Strength** shows a label and the entropy in bits, for example "Strong · 77 bits". The bits are calculated from the options, assuming a random choice:

- Password: length × log2(number of possible characters).
- Passphrase: number of words × log2(7,776), about 12.9 bits per word, plus a little for **Add a number**.

| Label | Entropy |
|---|---|
| **Weak** | below 50 bits |
| **Fair** | 50 to 63 bits |
| **Strong** | 64 to 99 bits |
| **Very strong** | 100 bits and more |

A six-word passphrase has 77 bits and counts as **Strong**. The default password (20 characters, all groups) is **Very strong**.

*Since 0.13 these thresholds rate random secrets more realistically.*

These labels apply to generated secrets only. Passwords that you typed yourself are rated differently in the [security report](Security-Report), because people choose passwords much less randomly.
