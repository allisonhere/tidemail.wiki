# Themes

Press `T` to open the theme picker, or pick one under Settings → Display. There
are 51 built-in themes in 23 families (Catppuccin, Tokyo Night, Rosé Pine,
Gruvbox, Nord, Solarized, Nightfox, Kanagawa, GitHub and others, plus the retro
`vt100` and `vt52` and three original palettes), grouped by family in the
picker. `↑`/`↓` preview a theme across the whole app, `Enter` keeps it and saves
it, and `Esc` puts the previous one back. Press `/` and type to search: every
word must match the family, the variant, the theme's name, or `light` / `dark`
(`rose dawn`, `light`, `night`). Each row has a swatch of the theme's accent,
success, warning, error and tag colors, and a sample below the list shows how
selection, text, links, quotes and status colors look in the highlighted theme.

![TideMail theme picker with theme families, palette swatches and a preview sample](https://raw.githubusercontent.com/wiki/allisonhere/tidemail/images/themes.png)

*The theme picker groups variants by family and previews their colors across TideMail. The sample beneath the list shows text, links, quotes, status colors, and tags.*

Every theme paints a solid background, the same color the picker shows, even when
your terminal has background opacity set (kitty, Ghostty and others). To let that
opacity show through instead, turn on **Settings → Display → Transparent
background** (`transparent = true` under `[display]`). Only the theme background
becomes see-through; selected rows, overlays and other surfaces stay solid.

Alert colors are the same in every built-in theme: green for OK, yellow for
cautions and warnings, and red for failures. Status bar pills use a fixed fill and
text color pair for each on every theme. Plain alert text uses the brighter color
on dark themes and the deeper one on light themes; for that text, the retro
`vt100` and `vt52` themes and `match-omarchy` keep their own. The values are listed in
[themes.md](https://github.com/allisonhere/tidemail/blob/main/docs/themes.md#alert-colors).

Every built-in theme is checked against WCAG-style contrast minimums by
automated tests. The full list of themes and variants, with where each palette
comes from and its license, is in
[themes.md](https://github.com/allisonhere/tidemail/blob/main/docs/themes.md).
Saved theme names from earlier versions keep working.

`match-omarchy` is a special entry for [Omarchy](https://omarchy.org) users: it
follows your current Omarchy desktop theme, remapped and contrast-corrected so
TideMail stays readable whatever palette Omarchy is on. It reads the palette
from `omarchy-theme-color` (falling back to
`~/.local/state/omarchy/current/theme/colors.toml`), works for both light and
dark Omarchy themes, applies the palette to both styled UI and terminal-default
text at startup, and repaints within a couple of seconds when you switch your
desktop theme — no restart. If Omarchy isn't installed it falls back to
`catppuccin-mocha`.

## Your own themes

Put a small TOML file in `~/.config/tidemail/themes/` (`$XDG_CONFIG_HOME/tidemail/themes/`)
and it appears in the picker under **Custom**, after `match-omarchy`, and in
**Settings → Display → Theme**. The file name is the theme's name: `ocean.toml`
is selected in `config.toml` as `theme = "user/ocean"`.

```toml
label = "Ocean"          # optional; shown in the picker, defaults to the file name
background = "#0b1d2a"   # required
foreground = "#d7e3ee"   # required
accent = "#4fb3d9"       # required: focus border, selection and links
muted = "#819aa9"        # optional
selection = "#244454"    # optional
surface = "#142d3b"      # optional: status bar, dialogs, inputs
unread = "#82c9aa"       # optional
```

| Rule | Detail |
|---|---|
| File name | `a-z`, `0-9` and `-`, 1 to 40 characters, not starting with `-`, then `.toml` (lower case). Other files, and names starting with `.`, are ignored. |
| Colors | Exactly `#rrggbb` (upper or lower case). Names, `#rgb` and anything else are rejected. A key that is present but empty is an error; leave an optional key out to leave it unset. |
| Keys | Only the keys above. An unknown or duplicate key rejects the file. |
| Label | At most 40 printable characters. |
| Size and count | A file is at most 4096 bytes. At most 256 theme files are read, in name order, from at most the first 1024 entries of the directory; anything beyond is reported, never silently dropped. |
| File types | Only regular files. Symbolic links, directories, FIFOs and devices are rejected without their contents being read, and a FIFO or device can never make TideMail wait. |

A theme is corrected the way `match-omarchy` is: text, borders, the accent and
the selection are nudged until they meet the same contrast minimums as the
built-in themes, and success, warning and error use the fixed alert colors
described above. The picker and Settings show the corrected result, so a
low-contrast palette cannot make the interface unreadable. Link, quote,
search-match, tag and cursor colors are not settable and follow the theme.

TideMail reads the folder at startup and again each time the theme picker or
Settings opens, so a file you add or edit shows up without a restart. A file it
rejects is skipped and reported on stderr at startup (`warning: theme file
"bad.toml": background must be #rrggbb`); the rest still load.

If `config.toml` names a custom theme whose file is missing or invalid, TideMail
shows the default theme with a note and **keeps the saved name**: saving other
settings does not change it, and the theme returns as soon as the file is valid
again. Choosing a different theme replaces it.

The file is the contract. Anything can write these files: you, a script, or a
tool. TideMail validates them on every read and never trusts what a file says
about colors. Custom themes need a Unix-like system (Linux, macOS, BSD); on
Windows the folder is ignored with a note. Reads and writes by TideMail's own
tools refuse to follow links and detect a file replaced between reading and
saving, but a program running as you can still modify your files: this is not a
security boundary against your own account.

### Theme Studio

**Theme Studio** is a first-party plugin that manages these files from inside
TideMail: a library of your themes with the active one marked, a file browser
to import a `.toml` from anywhere, an editor with a color picker for every
color, copies of the built-in themes as a starting point, duplicate, export
and delete. It is built from the TideMail repository
([`examples/plugins/theme-studio/`](https://github.com/allisonhere/tidemail/blob/main/examples/plugins/theme-studio),
see [Plugin UI](https://github.com/allisonhere/tidemail/wiki/Plugin-UI)) and is
not part of the plugin catalog yet.

![Theme Studio library listing three custom themes, with the active one marked](https://raw.githubusercontent.com/wiki/allisonhere/tidemail/images/plugin-theme-studio-library.png)

*The Theme Studio library. See [Theme Studio](Catalog-Theme-Studio) for more screenshots, including the preview and the editor.*

Studio is an ordinary plugin: TideMail draws its screens, and TideMail itself,
not the plugin, loads your themes folder. Studio writes through the same checks as
above (no links followed, no overwriting by accident, a file changed behind its
back is noticed), and an imported file is validated before you see it and again
when you save it. **Preview** opens an isolated sample drawn with the theme
(and lists any colors that had to be adjusted for readability) without changing
your theme. To use it, press `a` in the preview and confirm; that step is
TideMail's, works only for a saved theme, and never touches your tag colors. A
plugin's permissions, including Studio's, are not an operating-system sandbox.

---

[Source in TideMail at `8dcdf4a`](https://github.com/allisonhere/tidemail/blob/8dcdf4a81e6f5a5c17409a746f6afb33721b6b34/docs/themes.md)
