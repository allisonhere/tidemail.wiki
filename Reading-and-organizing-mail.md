# Reading and organizing mail

Use the three panes to choose an account or folder, select a message, and read
its contents. Press `Tab` or `Shift+Tab` to move between panes.

![An HTML newsletter in TideMail with its LINKS list visible](https://raw.githubusercontent.com/wiki/allisonhere/tidemail/images/reading-links.png)

*The reader displays the message alongside a LINKS list showing each link’s destination domain. This example uses fictional newsletter content.*

In the message list, press `Space` to select several messages. You can then
archive them with `a`, delete them with `d`, move them with `m`, or mark them as
read. Press `A` to select every message in the current view.
In the sidebar, `R` or `Ctrl+X` marks all messages in the selected mailbox or
account read on the server, including messages not yet cached. Local state and
unread badges update after confirmation. Failed mailboxes retain their local state.

Press `/` to search, `u` to show unread mail, and `t` to place starred messages
first. Search covers subject, sender, recipients, and message body across every
account and folder, and matches as you type.

Type `#` and a tag name to search by the tags shown on message rows:
`#github`, `#billing`, or any other category, and `#reply`, `#urgent`, or
`#important`. Tags match as you type (`#git` already finds `#github`), several
tags must all match, and they combine with words: `invoice #billing` finds
billing mail mentioning an invoice. Mail tags also match their IMAP keyword or
local name: `#$label4` or `#"To Do"`. Quote names containing spaces or punctuation.
Your corrections count, so a recategorized message is found under its new tag.
In the content pane, `Ctrl+E` shows the full headers and authentication results. `Ctrl+O` shows the message's
complete source exactly as the server stores it, fetched fresh and without
marking the message read; press `c` there to copy all of it to the clipboard.
It also works from the message list and the command palette ("View message
source"). `Ctrl+U` opens the mailing list's
unsubscribe option when the message provides one.

## Expandable conversations

Press `g` to toggle conversation grouping (also in Settings → Display).
Conversations start collapsed with `▸`; `Enter` on their parent expands or
collapses them with `▾`, keeping focus in the message list. The chevron uses the
existing spacer immediately before the sender; the read/unread indicator and
sender/subject columns stay fixed. Several conversations can stay open. Children
have muted `├─` / `└─` connectors at the parent's sender and subject column starts,
indenting only the child text. With the sender hidden, the chevron precedes the
subject and only the subject has tree connectors. Selection highlights the entire
row, including connectors and spacing. There are no message counts or duplicate
rows: the parent is a real email.

Moving through visible rows previews only that email. `Enter` on a child or
single message opens the reader; `Right` / `l` or `Tab` opens it for any row,
including a parent. Reader `Enter` still opens the selected or focused link;
`Esc` clears text selection first, then returns to the list. Double-click has
the same behavior as `Enter` on each row.

Parents follow the active message ordering: with Unread First, unread messages
precede read messages, newest first within each group. Starred First retains
its priority; Needs You, Waiting on Them, and Snoozed retain their view ordering.
Selection follows the email's database identity across sorting and refreshes.
If a selected parent becomes a child, its conversation opens to keep it visible.
Expansion lasts through refreshes in the same view; changing folders, searches,
or disabling grouping resets it.

Delete, archive, move, star, tags, and `Space` selection affect only the selected
email, including a parent. Removing a parent promotes the next-ranked surviving
email. Explicit multi-selection still acts on the selected emails.
When collapsed, a conversation shows unread if any member is unread. Pressing
`x` marks every member read if any is unread; if all are read, it marks every
member unread. The conversation stays collapsed. When expanded, both parent and
child rows show their individual read state, and `x` toggles only that email.
Single-message rows keep their normal individual behavior.

Marking an unread email read with `x` immediately advances to the next visible
email in its conversation, or the following list row when no conversation member
follows. Marking a collapsed conversation read advances to the next visible
conversation. At the end of the list, selection stays in place. The next target
is chosen before read-state sorting changes, and confirmation or reloads do not
undo the move. Marking read mail unread does not advance. Without advancement,
a collapsed read action follows its conversation's new parent while keeping it
closed; expanded selection follows the exact email ID. With explicit selection,
`x` toggles each selected email individually without advancing.

Expansion currently shows messages already included in the folder or search
results, not additional Sent or archived history. In Unread Only mode, read
messages remain hidden even when a conversation is expanded. A conversation
with only one visible unread email has no chevron.

## Thunderbird / IMAP mail tags

TideMail recognizes message tags stored as IMAP keywords, including Thunderbird's
five default tags: Important, Work, Personal, To Do, and Later. Custom keywords
initially appear under their identifiers. Thunderbird keeps tag names and colors
in its own settings, so TideMail cannot obtain custom names or colors from IMAP.
Keywords that servers and clients set to describe a message (`$Junk`, `$Forwarded`,
`$HasAttachment`, `$HasNoAttachment`, and similar) are status flags, not tags, and are
never shown. Tags appear below the date and sender in the message pane as well as on message
rows. Under **Settings → Display → Message tags**, turn off **Show tags in
message header** to hide only that content-pane row.

With a message highlighted or open, press `e` to correct its classification.
Use `↑`/`↓` to choose **Category** and `←`/`→` to select a choice. Important, Work,
Personal, To Do, and Later appear alongside the existing categories, with one
Personal choice. `Enter` saves the compatible tag to the server first, then saves
the local category correction. Other categories remain local.

`[x]` marks tags already saved on the server. `Space` explicitly adds or removes
the selected compatible tag. Existing custom tags also appear in the Category
choices; `Enter` adds one without changing the local category, and `Space`
toggles it. A new category never removes other tags. **No category**, **Use plugin
decision**, and `r` reset local corrections only; use `Space` to remove a server
tag. Removing a tag does not change a local classification correction.

A collapsed conversation edits only its representative message. Server changes
require a connection and support for the keyword. A failed server write does not
save a new local category correction. Cached tags remain visible offline, and
Thunderbird changes appear after a normal or manual sync. `+N` on a message row
indicates tags that do not fit. Open `e` to browse their names.

Under **Settings → Display → Tag names and colors**, use `←`/`→` to choose an
account, `↑`/`↓` to choose a discovered tag, `e` to rename its local label, `c` to
choose its color, or `r` to use the theme color. These changes affect only
TideMail, not Thunderbird's settings or server assignments. There is no keyword
entry form.

**Settings → Display → Tag style → Tag icons** shows colored tag-shaped glyphs
in message rows. This requires a Nerd Font with the Font Awesome tag glyph
`U+F02B` (``); disabling icons uses `#`. Settings previews the style, and the
editor keeps readable names. Existing style preferences stay unchanged until
you choose another style. This option changes appearance only.

AI/JEV behavior is unchanged and does not assign IMAP tags automatically.
Automatic Thunderbird profile import, offline queued edits, and bulk tagging are
not supported.

With **Focus line** on, Up/Down moves the reading highlight. With it off,
Up/Down scrolls one row. At the bottom, another Down selects the first LINKS
entry. Arrows then move between entries without wrapping; Up from the first
clears selection, and the next Up resumes scrolling. Selected LINKS entries
keep their highlight and chevron in both modes.

`o` or `Enter` opens a selected LINKS entry or a visible link deliberately focused
with the keyboard. New messages start with no link selected. Clicking a LINKS
entry selects it without opening it; ordinary body clicks and scrolling never
open links. `Ctrl+B` views the whole message in your browser. These actions use
**Browser command** from Settings → Display when one is set.

View in Browser (`Ctrl+B`) works from the message list or reading pane. It fetches
the original message without marking it read and opens its HTML as a private local
`.html` file in your browser: the **Browser command** from Settings → Display when
one is set, otherwise the system default (`xdg-open` on Linux). Messages without
HTML show a status message. Links are preserved. Remote content is blocked so
opening a message does not load tracking pixels: remote images, scripts, frames,
stylesheets, and web fonts are left out, and the status line reports how many
remote images were dropped. Press `Ctrl+B` again right away to reopen the message
with remote images loaded; this tells the sender the message was opened, so it only
happens when you ask. Embedded CID images are not exported. Exports are
written to a private per-user folder in the system temporary directory and
deleted automatically after an hour (older ones are also pruned when TideMail
starts).

When **Actionable links** is enabled in Display settings, the **LINKS** section
near the end of the message uses links from the displayed representation: HTML
links for HTML messages, or plain-text URLs when the reader displays plain text.
It does not combine links from both MIME alternatives. Entries show anchor text
or `[image: ALT TEXT]`, falling back to the URL when no description is available.
HTML entries come from anchor destinations and visible body URLs, not metadata,
image resources, scripts, or comments. A link that only wraps a hidden or 1x1
tracking pixel is left out. Available Outlook fallback anchor text
and button-input captions are also used when no ordinary anchor label is
available. Email actions appear as `[mailto: Approve]` or, without a description,
`[mailto: email action]`. Deliberately opening one starts TideMail's composer
using the account that received the source message, including in Unified Inbox.
If that account is unavailable, TideMail uses your default sender; if no usable
sender is available, it reports an error. The link can prefill To, CC, BCC,
subject, and body. All fields remain editable, and the account's normal signature
is inserted at the `⁂` marker when you send, just as for a new message. Nothing is
sent until you explicitly send it. `Ctrl+N` / `Alt+N` and `Alt+P`
select the next or previous entry and scroll it into view; the chevron, highlight,
and status counter follow together. New messages start unselected: the first Next
selects the first entry, and the first Previous selects the last. Press `o` or
`Enter` to open the selected entry. Switching messages or threads clears selection.
`Ctrl+C` on a LINKS row without a visual selection copies its full destination, even when
the label is shortened or the URL is too long for a terminal hyperlink. Explicit
text selections still copy the displayed text. Because the label is chosen by the
sender, each entry also shows its real destination host in parentheses, and a label
that names a different site than the link goes to (for example "paypal.com" over a
link to another domain) is marked with `!`.

## Managing folders

Gmail's standard folders appear in the System section: Sent Mail, Drafts, All
Mail, Trash, Spam, Starred, and Important. Inbox appears first under the account.
An unselectable server container does not hide its selectable subfolders.

Folders are your mail server's real folders, shown as a tree: a folder such as
`Work/Projects` sits under `Work`, and a folder with subfolders has a `▾`/`▸`
marker. If a server reports no hierarchy delimiter, its folders stay flat:
punctuation in names is literal, `n` creates at the account root, and nesting
or moving folders into/out of parents is unavailable. Reordering, renaming,
deleting, and moving messages still work. In the left pane:

- `Enter` or `Space` on a folder with subfolders collapses or expands it (the
  state is remembered). `←` collapses an open folder, or moves to its parent
  folder; `→` expands a collapsed one. A collapsed folder's unread count includes
  everything inside it. To fetch a folder that has subfolders, use `s`.
- `n` creates a folder: on a folder it makes a subfolder, on an account or
  section header a top-level folder. Type the name in the prompt row and press
  `Enter` (or `Esc` to cancel).
- `r` renames the selected folder; its subfolders come along.
- `d` deletes the selected folder from the server after asking. The prompt says
  how many subfolders go with it and that every message in them is deleted, and
  `y` or `Enter` confirms. The Inbox and system folders (Sent, Drafts, Trash,
  Junk, Archive, and Gmail's `[Gmail]` folders) can't be renamed or deleted.
- `H` hides the selected folder (and its subfolders) from TideMail's sidebar
  only; nothing changes on the server. "Show hidden folders" in the command
  palette lists them again, marked `(hidden)`, and `H` on one unhides it.
- `Shift+K` / `Shift+J` walk the selected folder up or down the tree one row at a
  time, and it is shown indented while it is inside a parent. Passing a sibling
  just reorders it (the order is local to TideMail). Moving onto an open folder
  that has subfolders puts it inside, as the first child going down or the last
  going up; moving past a parent's last or first subfolder takes it out, to just
  after or before that parent. Collapsed folders are stepped over, never entered.
  Moving in or out is a real move on the server, subfolders included, and is
  refused if the destination already has a folder of the same name. The Inbox
  and system folders can be reordered but never moved in or out.
- `>` nests the selected folder under the folder just above it, as its last
  child, even if that folder has no subfolders yet (Shift+J/K can only move into
  a folder that already has some). `<` moves it out of its parent to just after
  it. Both are real moves on the server, subfolders included. While a create,
  rename, move or delete is still running on the server, further ones are
  refused with a short notice, so a quick second keypress can't act on a name
  that is changing.
  A rename or move is also refused up front if any subfolder would land on an
  existing folder, and deleting a folder is refused if a system folder (such as
  a `\Sent` subfolder) is inside it.

The command palette has matching entries: New folder, Rename selected folder,
Delete selected folder, Hide or unhide selected folder, and Show hidden folders.
Creating a folder is also possible from the move picker with `n`.

## Needs You

**Needs You**, just below Unified Inbox in the sidebar, gathers the inbox
messages across every account that need you: ones tagged as needing a reply,
urgent, or important. Its number is how many there are, read or not. Reading a
message does not remove it; Needs You is about what still needs doing, not what
is unread (`u` still narrows the list to unread mail).

The tags come from annotations stored by plugins (for example TideMail Smart (JEV)),
from any plugin, installed or since removed. Without such a plugin Needs You
stays empty ("Nothing needs your attention."). Opening it only reads what is
already stored: it never runs a plugin or goes online.

The most pressing messages come first: urgent, then needing a reply, then
important (a message with several of these ranks higher), newest first within
each. With threaded conversations, qualifying messages are grouped and the
parent's tags combine those messages' signals. Children show their own tags.

If a message doesn't belong there, press `X` (or choose **Dismiss from Needs
You** in the palette). The message and its tags are untouched; TideMail just
remembers not to show it here, even if a plugin later tags it again. `Ctrl+Z`
while still in Needs You brings back the latest dismissal, and **Restore to
Needs You** in the palette does the same for a dismissed message opened from
its normal folder. **Why is this in Needs You?** lists the reasons and the
annotations behind them. All the usual actions (reply, archive, delete, move,
star, mark read) work on messages here. The sidebar count updates immediately
when you archive or move messages, including during the six-second undo
window. Delete works the same way: the message and its count leave the list at once and
stay hidden through folder switches, searches and reloads while the undo window runs and
while the server works, so it cannot flicker back. Only the status-bar pill shows the
countdown. The cursor stays on its message, or moves to the next one if the focused message
was removed; `Ctrl+Z` during the countdown restores the message in place. If the server
refuses, the message returns with an error, and the cursor goes back to it if you
haven't moved since, so pressing `d` again retries the same message. On Gmail, where
one message appears under several folders, the delete also hides and then removes its
copies in All Mail, Sent Mail and labels, so it doesn't reappear when you open another
folder. If the server never answers, it is restored
after 90 seconds with a "timed out" error; the next sync shows its real state.
Pending read/unread and destructive actions block conflicting operations on the
affected messages; other messages remain interactive. Mailbox/account mark-all-read
is blocked if a target mailbox has a pending read or destructive operation; retry
after it finishes. While mark-all-read runs, its target mailboxes are reserved.
If a server-confirmed delete cannot be removed from the local cache, TideMail
reports the cache error and keeps it hidden for this session. Later list reloads
retry local cleanup without repeating the IMAP deletion.
While a delete, archive, or move waits out its undo window, the status bar shows one pill,
for example `delete pending · ctrl+z undo`. It is yellow (`#FCD05F` with `#AA7B18` text) and
drains like a fuel gauge: the drained part swaps the two yellows, so the bright part shrinks
as the six seconds run out. Plain themes use brackets and show the whole seconds left
instead. Once the undo window has passed, the pill refills to bright yellow and reads
`deleting`, `archiving` or `moving to …` with a spinner while the server confirms. When it
does, the pill fades over 0.4 seconds into the green confirmation (`#70C68E` with `#1A5E33`
text), or into a red error pill (`#DD6A6A` with `#8C1A22` text) if the action failed. Other
errors in the status bar show as the same red pill, and every other status message
(synced, marked read, starred and so on) shows as the same green pill. Plain themes wrap them in
brackets instead.

Each delete, archive or move also writes two lines to the Logs pane: one when it is sent to the
server and one when it finishes, with how long the server work took and how long the app took to
see the result. If a pill ever seems stuck, those two times show which side was slow.

## Waiting on Them

**Waiting on Them**, below Needs You, lists conversations where you sent the
latest message and are waiting for someone else to answer, across every
account. It is worked out from the conversation itself, not from plugins:
nothing is classified and nothing goes online.

- A conversation appears when its newest real message is from you (from any of
  your configured accounts' addresses; display names don't count) and went to
  at least one other person. First messages count; a reply beforehand is not
  needed.
- It leaves as soon as someone else's reply arrives, and returns when you
  answer again.
- On a new install, only mail you send after TideMail was first set up can
  start a wait, so the first sync of years of Sent mail doesn't fill the view
  with old, already-handled conversations. Existing installs keep their
  current waits.
- Mail in Inbox, Sent, Archive, and other folders counts, so archiving a
  conversation doesn't hide it. Trash, Spam, and Drafts are ignored.
- Mail between your own addresses, and mail only to robots or lists
  (`noreply@`, `notifications@`, `mailer-daemon@`, obvious mailing lists), is
  left out. Bounces and drafts don't change a conversation's state.
- Mail you send from TideMail appears once TideMail has fetched your Sent
  folder, which it does right after sending. Mail sent from your phone or
  webmail appears after your next sync of Sent (`s` in Waiting on Them syncs
  inboxes and Sent folders).
- The longest wait comes first. The sender column shows who you're waiting
  for (`↗ Sarah +1`); the number beside the entry counts conversations.

Press `X` (or **Stop waiting** in the palette) to stop tracking a
conversation; `Ctrl+Z` right after, or **Resume waiting**, brings it back. This
only affects the current wait: if they reply and you answer again, or you send
another nudge, the conversation appears again. Stopping never changes your
mail or any plugin annotations. **Why is this in Waiting on Them?** says when
you sent the latest message and who you're waiting for.

Waiting on Them and Needs You are independent. After you reply, an old plugin
tag may still keep the message in Needs You until you dismiss it there.

## Snooze

Press `Z` (or **Snooze** in the palette) to hide something from Needs You or
Waiting on Them until later. In Needs You it snoozes the message (or every
selected message); in Waiting on Them it snoozes the conversation; elsewhere it
snoozes messages so they stay out of Needs You. With several messages selected,
the picker opens once and snoozes them all to the same time.

| Choice | Wakes at |
| --- | --- |
| Later today | 7:00 PM today; after 5:00 PM, three hours after the next full hour |
| Tomorrow morning | 8:00 AM tomorrow |
| Tomorrow evening | 7:00 PM tomorrow |
| This weekend | 9:00 AM Saturday (next Saturday once this Saturday's has passed) |
| Next week | 9:00 AM next Monday |
| Pick date/time | any future time, typed as `YYYY-MM-DD HH:MM` (past times are refused) |

Times are your local time (daylight-saving changes keep 9:00 AM at 9:00 AM)
and are stored as absolute times.

Snooze is local to TideMail. It creates no folder on the server, doesn't move
or archive anything, doesn't change read state, and leaves plugin tags alone:
the mail stays in its normal folders. **Snoozed**, below Waiting on Them, lists
what's snoozed, soonest to wake first, with the wake time in place of the date;
`Z` there unsnoozes, and **Why is this snoozed?** shows until when.

When a snooze ends, TideMail checks the item again: it comes back only if it
still needs you or is still waiting, using whatever plugin tags it has by then.
A dismissal or Stop waiting still applies after a snooze ends; snoozing never
clears them. If someone replies to a snoozed waiting conversation, the snooze
ends at once (the conversation isn't waiting any more, though the reply may
show up in Needs You). If you write again, that's a new wait and it shows
normally. Snoozes that came due while TideMail was closed end when it starts.
There's no notification when a snooze ends; the item simply reappears.

Receipt tables keep item descriptions, quantities, and prices together, even
when the sender uses ordinary cells for headings or merges cells for totals.
Amounts align on the right. When columns would be too cramped, each row becomes
a labelled record; tables without headings use label/value pairs for two-column
rows. This adapts automatically as you resize the reading pane. Complex tables
with row-spanning cells retain the simpler text fallback.

Newsletters keep each card together: an image stays next to its heading,
description, and button, and a thin rule separates one card from the next.
Cards that sit side by side in a browser stack in reading order, left to right
and then top to bottom. Quoted and forwarded messages are not grouped.

On a terminal with Kitty graphics support — Ghostty, Kitty, Rio —
images embedded in the message (CID parts, inline data URIs, and
content-location references) are drawn as real raster images inside the reading
pane. They are scaled to the pane width and to the sender's width and height,
never stretched or enlarged, and scroll, clip, and reflow with the surrounding
text. Changing the terminal font size re-lays them out for the new cell size. Remote images are blocked for
privacy: press `i` in the content pane to load them for the message you are
reading. On terminals without graphics support, every image becomes a labelled
text placeholder such as `[image: Fall sale]`, and the message stays readable.
Set `[display] images = "off"` to use placeholders everywhere, including on a
graphics-capable terminal.

Images supplied as MIME parts stay local even when their Content-Location is
an HTTPS URL. If a previously loaded remote image has left the image cache,
press `i` again when prompted to reload it.

Choose **Settings → Display → Reading → Images** (`Auto` or `Off`) and press
`Ctrl+S` to save. The change takes effect immediately; remote images still require
`i` to load. The setting also shows whether inline images are supported.

TideMail picks the graphics mode from your terminal's environment. If that finds
nothing (for example inside a terminal multiplexer such as Herdr), it asks the
terminal at startup whether it supports Kitty graphics and uses them if it
does, so no setup is needed. To force the choice, set
`TIDEMAIL_IMAGE_PROTOCOL=kitty` or `none`.

**foot and WezTerm: inline images are currently unsupported.** TideMail uses
text placeholders there because the renderer requires Kitty Unicode placeholders
and virtual placements. foot supports Sixel images, which this renderer does not
use. Email text and attachment saving still work; pressing `i` does not enable
image display in these terminals.

Search only reaches mail TideMail has cached. The first sync fetches the 100
most recent inbox messages and 25 messages from other folders, whose attachments
can make each batch much larger. Moving down past the last message in a folder
pulls the next 100 from the server, so you can page back as far as it goes.
Incremental sync also fetches at most 100 messages per page and continues through
the backlog automatically, keeping its previous sync watermark until complete.

Filter deletes remove the cached message only after the server succeeds; failures
are reported in TideMail. Remote moves refresh the destination using its server
message identifiers. Actionable links with terminal controls or Unicode line/paragraph separators are
rejected. Labels stay on one row so the displayed entry matches its activation
target. Mail text drops bare carriage returns while retaining CRLF line breaks.

---

[Source in TideMail at `5f0c5d2`](https://github.com/allisonhere/tidemail/blob/5f0c5d28154ee971300eec9aa5422e61ae0278ce/docs/guide.md)
