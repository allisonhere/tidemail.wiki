# Plugins (experimental)

TideMail can run external plugins that classify mail from its metadata and
attach **annotations** such as `needs_reply=true` or `category=billing`.
TideMail stores the annotations, shows them as tags in message rows, and uses
them for views like **Needs You**. Plugins never change mail, and nothing a
plugin returns is treated as an instruction.

- A plugin is an external executable plus a `plugin.toml` manifest, installed
  in `$XDG_CONFIG_HOME/tidemail/plugins/<name>/` (or
  `~/.config/tidemail/plugins/<name>/` when `XDG_CONFIG_HOME` is unset).
- TideMail writes one JSON request to its stdin; it writes one JSON response to
  stdout. Any language works.
- Plugins receive header-level metadata only (sender, recipients, subject,
  date, flags), never passwords or tokens. The one exception is a
  cryptography plugin that declares `message_raw` or `message_compose`: it is
  handed the encrypted or signed part of a message you open, or the content of
  a message you send with Sign or Encrypt on.
- Report plugins can ask TideMail read-only, allowlisted queries (message and
  thread lists, stored annotations, aggregate analytics). TideMail runs them
  itself; plugins never get database access.
- Plugins provide semantics; TideMail controls presentation. Tag styles and
  colors come from the user's settings and theme, never from a plugin. A plugin
  can still open **screens** (lists and forms that TideMail draws) or, after
  your approval, a **terminal program** of its own; see
  [plugins/ui.md](https://github.com/allisonhere/tidemail/wiki/Plugin-UI).
- Plugins are not sandboxed by the operating system. Only install plugins you
  trust.

## For users

How to run plugins (**Run plugin**), read and clear annotations, turn on
automatic processing, change plugin settings, and pick tag styles and colors:
see the user guide, [guide.md › Plugins](https://github.com/allisonhere/tidemail/wiki/Plugins).

## For plugin authors: Plugin API v1

The developer documentation is in [`docs/plugins/`](https://github.com/allisonhere/tidemail/wiki/Plugin-API):

| Page | Covers |
| --- | --- |
| [README](https://github.com/allisonhere/tidemail/wiki/Plugin-API) | overview and architecture |
| [getting-started](https://github.com/allisonhere/tidemail/wiki/Plugin-Getting-Started) | build your first plugin, step by step |
| [manifest](https://github.com/allisonhere/tidemail/wiki/Plugin-Manifest) | `plugin.toml` fields and discovery |
| [protocol](https://github.com/allisonhere/tidemail/wiki/Plugin-Protocol) | envelopes, methods, metadata, stdout/stderr |
| [permissions](https://github.com/allisonhere/tidemail/wiki/Plugin-Permissions) | what each permission allows |
| [presentation](https://github.com/allisonhere/tidemail/wiki/Plugin-Presentation) | explaining results to people |
| [annotations](https://github.com/allisonhere/tidemail/wiki/Plugin-Annotations) | limits, replace-on-success, conventional keys, reclassification |
| [events](https://github.com/allisonhere/tidemail/wiki/Plugin-Events) | `message.received` for new mail |
| [settings](https://github.com/allisonhere/tidemail/wiki/Plugin-Settings) | bool/select/secret settings and `plugin.test` |
| [queries](https://github.com/allisonhere/tidemail/wiki/Plugin-Queries) | `report.run` and read-only queries |
| [analytics](https://github.com/allisonhere/tidemail/wiki/Plugin-Analytics) | aggregate statistics |
| [views](https://github.com/allisonhere/tidemail/wiki/Plugin-Views) | structured report views drawn in the user's theme |
| [security](https://github.com/allisonhere/tidemail/wiki/Plugin-Security) | trust model and runtime restrictions |
| [distribution](https://github.com/allisonhere/tidemail/wiki/Plugin-Distribution) | the official catalog and how TideMail installs plugins |
| [compatibility](https://github.com/allisonhere/tidemail/wiki/Plugin-Compatibility) | what API v1 promises |
| [ui](https://github.com/allisonhere/tidemail/wiki/Plugin-UI) | `ui.screen` and `ui.terminal`: declarative screens, theme previews, terminal hand-over |
| [developer-tools](https://github.com/allisonhere/tidemail/wiki/Plugin-Developer-Tools) | `tidemail plugin scaffold`, `validate` and `test` (including screens) |

Small, tested example plugins are in
[`examples/plugins/example/`](https://github.com/allisonhere/tidemail/blob/main/examples/plugins/example),
[`examples/plugins/analytics/`](https://github.com/allisonhere/tidemail/blob/main/examples/plugins/analytics) (a report) and
[`examples/plugins/screen/`](https://github.com/allisonhere/tidemail/blob/main/examples/plugins/screen) (a screen). The
first-party [Theme Studio](https://github.com/allisonhere/tidemail/blob/main/docs/themes.md#theme-studio) is in
[`examples/plugins/theme-studio/`](https://github.com/allisonhere/tidemail/blob/main/examples/plugins/theme-studio). A
GnuPG plugin that decrypts, verifies, signs and encrypts mail is in
[`plugins/pgp` in the plugins repository](https://github.com/allisonhere/tidemail-plugins/tree/main/plugins/pgp).

## For TideMail contributors

The runtime is `internal/plugin` (discovery, manifest and protocol validation,
process handling, permissions, annotation parsing, automatic events, query
validation and the report round driver in `query.go` and `report.go`). Report
queries execute in `internal/pluginquery`, which reads header columns through
`internal/db` and shares conversation threading with the UI through
`internal/conversation`. The UI side is in `internal/ui` (`plugins.go`,
`plugin_bulk.go` for multi-message runs, `plugin_report.go`,
`plugin_annotations.go`, `tags.go` for tag rendering, `plugin_events.go`,
`plugin_settings.go`), and annotation storage is `internal/db`. See
[architecture.md](https://github.com/allisonhere/tidemail/wiki/Architecture#plugins). Tests in
`internal/plugin/docs_test.go` check the examples in `docs/plugins/` against
the code, so keep them in step when the protocol changes.

---

[Source in TideMail at `ff64821`](https://github.com/allisonhere/tidemail/blob/ff6482114bc330ca3741febf4a1437f4a3e01089/docs/plugins.md)
