*Since 0.26.*

You can share an entry with someone who has no KeePort account – a colleague, a craftsman, a guest – through a link. The link works for a limited time and a limited number of views; afterwards the secret is deleted from the server.

The entry is encrypted in your browser. The key is only in the link, in the part after `#`, which browsers never send to a server. KeePort stores only the encrypted data and cannot read it – neither can your administrator.

*Since 0.35.2*, only someone with the **whole link** can reach a share: the share's ID alone (for example from a proxy log) shows nothing and cannot use up the share's wrong-password attempts. When the recipient opens the link, the key is removed from the address bar and the browser history.

Sharing is **off** until an administrator turns it on (see [Admin console](Admin-Console#sharing-secrets)). You need read-write access to the vault.

## Share an entry

1. Open the entry.
2. Click **Share…** at the bottom of the entry panel.
3. Choose **What to share**. Title, username, password and website are ticked; notes, custom fields and the TOTP secret have to be chosen. Only fields with a value are listed.
4. Optionally write a **message to the recipient**. It is encrypted together with the entry.
5. Choose how long the link is **valid** (1 hour up to the limit your administrator set) and how often it **can be opened** (default: once).
6. Optionally protect the link with a **password** (see below).
7. Check the **label**. It is the only readable text the server keeps; it appears in your list of shares and for your administrator. It is "Shared entry" by default – do not put the secret itself there.
8. Click **Create link**.

![Share dialog](images/vault-share.webp)

**Copy the link now.** It is shown only once, because the server does not know the key and cannot show it again. Send it by chat or e-mail; **Open in e-mail app** prepares an e-mail with the link.

Share the **TOTP secret** only if the recipient should have the second factor too: whoever has it can create sign-in codes forever.

## Password for the recipient

With **Protect with a password**, the recipient needs the link **and** the password. Give the password another way, for example by phone, so someone who only sees the message with the link cannot open it. **Generate** suggests four random words.

A wrong password does not use up a view. After ten wrong attempts the link is locked and the secret deleted.

Your administrator can require a password for every link.

## E-mail options

If your administrator allows it and e-mail is set up, the dialog has a field for the **recipient's e-mail address** and two options:

| Option | Effect |
|---|---|
| **Recipient must confirm this address with a code** | Before the secret can be opened, KeePort sends a six-digit code to the address. A forwarded or intercepted link alone is not enough. |
| **Send the link by e-mail from KeePort** | KeePort sends the link to the recipient. For this moment the server sees the key, as does the mail provider – so a password is required, and KeePort never sends it. The e-mail is deleted from KeePort's database once it is sent. |

## What the recipient sees

The recipient opens the link and sees who shared something, until when it is available and how often it can still be opened. Only **Open secret** counts as a view – link previews in chat apps and mail scanners do not use it up.

After opening, the fields are shown with copy buttons; passwords stay hidden until **Show** is clicked. The page says whether the secret was deleted or can be opened again. An expired, used-up or revoked link only shows "This secret is no longer available".

![Recipient page](images/share-recipient.webp)

The recipient page works without an account and contains none of the web vault's code. It is never cached or indexed by search engines.

## Your shares

**Profile → Shares** lists your links with label, vault, validity, views and status:

| Status | Meaning |
|---|---|
| **Active** | The link works. |
| **Used up** | All views were used; the secret is deleted. |
| **Expired** | The validity ended; the secret is deleted. |
| **Revoked** | You or an administrator revoked it. |
| **Locked** | Too many wrong passwords or codes. |

**Revoke** deletes the secret at once; the link stops working. Ended shares stay in the list for 30 days.

A link also stops working when your administrator turns sharing off for you or for the vault.

## See also

- [Privacy and security](Privacy-and-Security#sharing-secrets) – what the server sees of a share.
- [Admin console](Admin-Console#sharing-secrets) – rules for sharing.
