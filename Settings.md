# Settings

Press `S` to open Settings.

![TideMail Settings open to Display options](https://raw.githubusercontent.com/wiki/allisonhere/tidemail/images/settings.png)

*Display settings include the theme, layout density, pane corners, icons, and sidebar visibility. Move between sections on the left and edit their options on the right.*

Under **Display**, **Pane header bars** controls the title-and-shortcut row above
each pane. When disabled, those rows disappear to make more room for content;
the focused pane's title and shortcuts appear in the bottom status line instead.
Global message search uses a dedicated row above message subjects while active.

**Needs You in sidebar** and **Waiting on Them in sidebar** (both on by default)
hide those two rows when turned off. Only the row goes away: nothing is deleted,
`Z` snooze and dismissals still work, and turning the setting back on restores the
view as it was. If you turn off the view you have open, TideMail returns to the
Unified Inbox.

**Mouse support** is off by default, so your terminal's own native
click-drag text selection and copy keep working untouched. Turn it on to use:

- **Click** a sidebar row, a message row, or a pane to focus or select it.
  Reading-pane clicks never open links. Clicking displayed text in a LINKS entry
  selects that entry; other content clicks only position or focus the reader.
  Press `o` or `Enter` to open a deliberately selected entry.
  While message search is active, clicking its search row resumes editing the query.
- **Double-click** a conversation parent to expand/collapse it; a child, single
  message, or draft opens. This matches `Enter`. On a sidebar row it also matches
  `Enter` (expand/collapse, or sync the folder).
- **Scroll wheel** over the sidebar or message list moves the selection three
  rows at a time; over the reading pane it scrolls three rows and clears link
  selection. With **Focus line** on, keyboard reading resumes in the visible text.
  The wheel never changes which pane is focused.
- **Right-click** a row to select it and open a small menu at the pointer with
  just the actions for what you clicked: a folder offers sync, new, rename,
  hide/unhide, and delete; an account offers new folder, sync all, and manage
  accounts; a message (in the list or the reading pane) offers reply, reply all,
  forward, archive, move, delete, read/unread, and snooze. Click an item to run
  it, or use `j`/`k` (or the arrows) and `Enter`; `Esc` or a click elsewhere
  closes it. The full command palette is still on `:` / `Ctrl+P`.

Clicks and the wheel do nothing while Settings, the Account Manager, Compose, or
any other overlay is open. Turning mouse support on trades away your terminal's
native click-drag text selection while it's enabled.

- Display: theme, icons, support reminder, tag style and colors, message tags (header row, tag names and colors), Needs You and Waiting on Them sidebar rows, date format, mark-read behavior, focus line, show sender, unread-first ordering, actionable links, reading width, browser command, density, show email headers, desktop notifications, mouse support, and quit confirmation
- Editor: compose keys, vim keys, advanced regex search, spell check and its language, send delay, and maximum delivery attempts
- CLI: quit after send or draft, skip the review step, and the default signature for the interactive `tidemail cli` wizard
- Accounts: connection details, From address, signature, color, and sync interval.
  An account's color accents its own mailbox pane (unread text, the focused
  header, and the border) when that mailbox is selected directly, and tints
  each of its messages in mixed views — Unified Inbox, Needs You, Waiting on
  Them, and Snoozed — so you can still tell accounts apart at a glance when
  browsing across all of them.
- Updates: check, install, restart, or copy a manual install command
- Changelog: read the release notes bundled with your installed version, newest first, offline. Scroll with `j`/`k` or the arrow keys, page with `PgUp`/`PgDn`, and jump with `g`/`G` (or `Home`/`End`); `Esc` or `←` returns to the sections list
- AI: OpenAI, Claude, Gemini, or Ollama summary settings
- Advanced: logs and feed max body size
- Support: an animated neon café scene with a midnight blue and violet backdrop, cyan buttons, and pink and lilac lights (swaying string lights, a steaming mug, Pac-Man chasing a coffee cup). After one lap, he catches the coffee near the center of the counter in a slow, expanding neon explosion whose dots fade to white, hops upward, and falls into smaller gravity-driven bounces until he settles. A broom sweeps him off the right edge, then the chase restarts. Choose the Buy me a coffee or Copy link button with Up/Down and press Enter; Ctrl+C also copies the link, and Esc returns to Settings sections
- About: Support Tidemail, repository, and issue links, shown over an animated night-sea scene (stars, moon, a self-drawing TIDEMAIL wordmark, and rolling waves). The animation settles after about 40 seconds
- Plain (VT52) themes keep the original static About and Support pages instead of the animated scenes

Open the command palette with `:` or `Ctrl+P` and choose **Support Tidemail**
to go directly to the same Support page. Browser-launch failures leave the URL
in the status line so it can still be copied. Tidemail does not show donation
prompts during normal email use. A Pac-Man and coffee cup circle the page's
white dotted border only while Support is open.

### Pending read/unread changes

Read/unread requests show an animated Braille indicator (four frames per
second; `~` in plain or icon-disabled display) and lock the affected messages
against further read/unread changes. Unread-to-read `x` actions advance the
cursor immediately to the next visible email or collapsed conversation. Other
messages remain available while the server operation is pending.

Messages retain their local read state, unread count, and sorting classification
until the server confirms. Successful updates are saved locally and the current
view reloads using its existing ordering, preserving the highlighted message by
ID where it remains visible. This includes Unread First ordering and Unread Only
filtering. A conversation's parent can change as its members change read state.
Read reconciliation keeps collapsed selections on their conversation without
opening it; expanded selections retain their exact email ID. Intentional `x`
advancement retains its next target through that reconciliation. Passive refreshes
continue to preserve message identity. A pending message's row number can shift
as other completed messages move.

The indicator takes the place of the row's unread or cursor marker until the
server confirms, so the row does not shift; the highlight still marks the
cursor row. A collapsed parent shows pending while any member in the current
result is pending, and refuses another conversation toggle until those operations
finish. Expanded rows show only their own pending state. Failures clear pending and appear in
the existing status/log mechanism without changing that operation's local read
state. Mixed bulk actions apply successful groups and leave failed groups
unchanged. There is no automatic retry or rollback. Other clients and normal
synchronization can still change server state; a timeout may occur after the
server applied a change, which later synchronization reconciles.

Grammar checks can be canceled with Esc while retaining editable compose text.
Ctrl+C or Ctrl+Q during a grammar check cancels it and follows the normal quit flow.
Late grammar results are ignored; pending draft persistence remains protected.
OAuth refreshes run independently per account. A malformed COPY acknowledgment
triggers one fresh-connection source cleanup attempt without repeating COPY;
if cleanup fails, TideMail reports the completed copy and unconfirmed removal.

Message deletion updates its cached message, attachments, search index, and
deletion marker in one transaction. Needs You dismiss/restore targets the
selected email; failures leave the database unchanged. A failed
Ctrl+Z restore keeps undo available for retry after the write finishes.

Removing an account also removes its cached search entries atomically with the
account's local mail cache.

OAuth accounts require **IMAP TLS** and encrypted SMTP, including localhost.
For SMTP port 587, enable **SMTP TLS** (STARTTLS); port 465 uses implicit TLS.
TideMail rejects plaintext OAuth configurations before connecting or refreshing
credentials, and never sends the OAuth bearer response over an unencrypted SMTP
connection.

Message-list focus stays visible after resizing, including after navigating on a
very short terminal. Full-width plain-text mail reserves its left inset before
wrapping, preserving the final character on each line. Legacy MIME-encoded
subjects and address display names are decoded in the message list and reader.

---

[Source in TideMail at `5f0c5d2`](https://github.com/allisonhere/tidemail/blob/5f0c5d28154ee971300eec9aa5422e61ae0278ce/docs/guide.md)
