# Plugin catalog

The official TideMail plugins, one page each, with screenshots from TideMail running on fictional sample mail.

| Plugin | What it does | Reads | Network |
| --- | --- | --- | --- |
| [Theme Studio](Catalog-Theme-Studio) | Create, import, edit, preview and export custom themes. | Theme files only | No |
| [TideMail Analytics](Catalog-Analytics) | A read-only dashboard of your mail: volume, busiest times, busiest conversations. | Counts and conversation lists from TideMail's local cache | No |
| [TideMail Smart](Catalog-Smart) | Tags mail that needs a reply, is urgent or important, and its category. | Message headers | Optional, only in the Jev modes |
| [Spam & Phishing Guard](Catalog-Spam-Guard) | Warns about phishing, spoofed senders and scam mail. | Message headers | No |
| [Unsubscribe+](Catalog-Unsubscribe-Plus) | Finds newsletters, automated senders and unsubscribe options. | Message headers | No |
| [PGP (GnuPG)](Catalog-PGP) | Decrypts and verifies received mail, signs and encrypts outgoing mail with your own GnuPG keyring. | The encrypted or signed part of mail you open or send with Sign/Encrypt on | No |
| [TideContacts](Catalog-TideContacts) | A shared address book inside TideMail, with a launcher for the standalone TideContacts CRM. | Your TideContacts address book; subjects and dates for recent correspondence | No |

## Installing a plugin

Open the plugin list with `ctrl+p` → **Plugins (experimental)** and press `b` to browse the catalog. Each page above also has an Install section. Theme Studio is built from the TideMail repository and TideContacts comes with the TideContacts project; neither is in the in-app catalog yet.

Plugins run as you. TideMail limits what it sends them and checks what they send back, but this is not an operating-system sandbox. Install only plugins you trust. See [Plugin security](Plugin-Security) and [Plugin permissions](Plugin-Permissions).

## More

- [Use plugins](Plugins): turn on automatic processing, read tags, change plugin settings.
- [Build a plugin](Plugin-Getting-Started) and the [Plugin API](Plugin-API).
- [Plugin screens and terminal hand-over](Plugin-UI).
