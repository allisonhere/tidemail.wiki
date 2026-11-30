# TideContacts

A shared address book inside TideMail, and a one-key launcher for the standalone TideContacts CRM. Both use the same TideContacts database, so there is no second copy of a contact to keep in sync.

| | |
| --- | --- |
| Plugin id | `tidecontacts` |
| Version | 0.2.0 |
| Type | Contacts plugin, with a terminal hand-over to the Advanced CRM |
| Reads | Your TideContacts address book. For recent correspondence, the subjects and dates of messages in TideMail's local cache, matched by exact email address. Message bodies and attachments never cross the plugin bridge. |
| Writes | Local contacts in your TideContacts database (add and edit). Folder contacts are read-only. It never changes mail. |
| Network | No. Connected vCard folders are read from local files; vdirsyncer owns any CardDAV sync. |
| Needs | The TideContacts program. The plugin folder bundles a matching copy. |

## What it does

Press `C` in TideMail. With the plugin installed and `TideContacts` chosen as the default view, you get a People list backed by TideContacts.

![TideContacts People view in TideMail: six people, recent correspondence and the key hints](https://raw.githubusercontent.com/wiki/allisonhere/tidemail/images/plugin-tidecontacts-people.png)

*The shared address book. The header says which address book you are in. This screenshot uses TideContacts' fictional demo data, so it says DEMO.*

The same list feeds compose: `Ctrl+T` in To, Cc or Bcc looks people up through the plugin when no other contacts provider is configured. All email addresses on a contact are available there.

Press `A` to open the **Advanced CRM**. TideMail pauses and hands your terminal to TideContacts. Quit it to return to TideMail.

![The standalone TideContacts app showing People, with a contact's details and notes](https://raw.githubusercontent.com/wiki/allisonhere/tidemail/images/plugin-tidecontacts-advanced-crm.png)

*Advanced CRM, launched from TideMail with `A`. It also has organizations, relationships, activities, tasks, projects, pipelines and insights.*

## Install

TideContacts is not in the in-app catalog. Its plugin comes with the TideContacts project, in [`plugins/tidemail`](https://github.com/allisonhere/tidecontacts/tree/main/plugins/tidemail).

From a TideContacts checkout next to a TideMail checkout:

```sh
make install-tidemail-plugin
```

This adds the plugin to TideMail's normal plugin directory (`~/.config/tidemail/plugins/tidecontacts/`). It does not read, migrate or import any contacts. The first time you open People, TideContacts opens its normal database and applies its migrations if needed. Keep a backup before opening an older database with a newer version.

With Nix, the package ships the plugin at `share/tidemail/plugins/tidecontacts`. Link it into the plugin folder:

```sh
mkdir -p ~/.config/tidemail/plugins
ln -s ~/.nix-profile/share/tidemail/plugins/tidecontacts ~/.config/tidemail/plugins/tidecontacts
```

The plugin needs a TideMail version that knows the `contacts_write` permission. An older TideMail shows the plugin in red with `manifest has unknown keys: permissions.contacts_write`. Update TideMail and restart it. Do not remove the permission from the manifest: adding and editing contacts needs it.

Plugins are not sandboxed by the operating system: a plugin, and the program it bundles, runs with your user rights. Only install plugins you trust. See [Plugin security](Plugin-Security).

![The plugin list showing TideContacts, with Look up contacts and Edit address-book contacts allowed](https://raw.githubusercontent.com/wiki/allisonhere/tidemail/images/plugin-tidecontacts-plugin-list.png)

*The plugin list. TideContacts is granted contact lookup and contact editing. Message body, network and the rest are not.*

If another contacts provider is explicitly configured, TideMail keeps using it. To use this plugin instead, set `provider = "tidecontacts"` under `[contacts]` in `config.toml`.

## Using it

| Key | Action |
| --- | --- |
| `C` | Open contacts |
| `n` | Add a person (an email address is required) |
| `e` | Edit a local person: name, email, phone, organization and note |
| `/` | Search, then `Enter` to load the results. `Esc` clears the query. |
| `c` or `Enter` | Write an email to the selected person |
| `r` | Reload People and refresh connected vCard folders |
| `A` | Open the Advanced CRM |
| `L` | Open TideMail's own local address book, which stays separate |
| `Esc` | Close |

The list loads at most 200 people. Search to narrow a larger address book. Only active people with an email address appear. Saving a duplicate email address is refused.

To connect a local vCard folder (khard, vdirsyncer), open the Advanced CRM and choose **Import data… → khard / vdirsyncer**. Contacts from a folder are labelled **folder · read-only**. Edit them in the original tool, then press `r`.

## Settings

Open the plugin list (`ctrl+p` → **Plugins (experimental)**), select **TideContacts** and press `s`. Changes save immediately.

![TideContacts plugin settings: default contacts view, contact data, check connection and open Advanced CRM](https://raw.githubusercontent.com/wiki/allisonhere/tidemail/images/plugin-tidecontacts-settings.png)

*Settings. Here the contact data is forced to demo by the demo launcher used for the screenshots.*

| Key | Label | Options / default | Meaning |
| --- | --- | --- | --- |
| `default_view` | Default contacts view | `TideContacts`, `TideMail local`; default `TideContacts` | What `C` opens. TideMail's local contacts stay a separate address book. |
| `data_profile` | Contact data | `Real contacts`, `Demo contacts`; default `Real contacts` | Applies to TideContacts only. Demo uses fictional data, seeded once and kept apart from your real database. |

The settings screen also has two actions: **Check connection** shows the profile and the number of active people (it is read-only and does not create or migrate the database), and **Open Advanced CRM** launches the bundled app with the selected profile.

## Privacy and permissions

`plugin.toml` declares two permissions:

- `contacts_read`: look up contacts, for the People view and for `Ctrl+T`.
- `contacts_write`: add and edit contacts in TideContacts.

It declares no message, annotation or network permission. See [Plugin permissions](Plugin-Permissions).

The Advanced CRM is a separate program running on your terminal while TideMail waits. TideMail cannot filter or limit what it does.

## Limits

- The simple view has no delete action. Use **L** for TideMail's separate local address book, or the Advanced CRM.
- TideMail's own contacts are not imported into TideContacts automatically.
- Folder contacts are read-only in TideMail.
- At most 200 people are listed at once. Recent correspondence shows up to 15 matching subjects.
- The Advanced CRM is a full-screen terminal program, not a TideMail screen.

## Source

- Plugin: [`plugins/tidemail` in TideContacts](https://github.com/allisonhere/tidecontacts/tree/main/plugins/tidemail)
- Guide: [TideMail plugin guide](https://github.com/allisonhere/tidecontacts/blob/main/docs/tidemail-plugin.md)
- Also see [Contacts](Contacts) for TideMail's own address book.
