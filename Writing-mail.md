# Writing mail

Press `c` to compose a message, or `r` to reply and `Ctrl+R` to reply all (from the
message list or content pane). Reply all puts the sender (or Reply-To) in To and the
other recipients in Cc, leaving out your own addresses. Recipient lines too long for
the field scroll sideways as you type or move the cursor. TideMail
saves your work to the sending account's Drafts folder as you type, including Bcc,
the selected From alias, and the PGP settings. Open Drafts
and press `Enter` to continue writing, or `d` to delete a draft. The preview pane
shows the first 64 KB of a very large draft and notes how much is hidden.
Drafts do not support archive, move, read/star toggles, or message selection.
Autosaves run one at a time and include edits made during an earlier save.
Closing, discarding, or sending waits for a pending save; if saving fails, the
composer keeps your text and shows the error so you can retry.

![TideMail composer with From, To, Cc, Bcc, Subject and message body fields](https://raw.githubusercontent.com/wiki/allisonhere/tidemail/images/compose.png)

*The composer keeps the sending account, recipients, subject, and body together, with keyboard actions along the bottom. The account shown is fictional.*

In the header rows (From, To, Cc, Bcc, Subject), `Down` and `Up` move to the next or
previous row, like `Tab` and `Shift+Tab`, except that `Up` stops at the top row. While
the recipient suggestions are open, `Up` and `Down` choose a suggestion instead. In the
body they move the text cursor.

With one sending address, compose starts in **To** so you can type immediately.
With multiple accounts or sending addresses, it starts in **From**, which works as a sender picker.
Focus it with `Shift+Tab` or `Up` from the To row, then press `Enter` or `Space` and
choose the account or one of its other From addresses. `Ctrl+U` cycles through
the same list. An additional address uses its parent account's SMTP settings,
Drafts folder, and signature. The selected address stays with a draft and queued
send, including retries. If the address is removed before a retry, TideMail
stops the send and reports that the address must be restored or the message
edited. Reopening a draft whose address was removed shows a warning and selects
the account default. Replies preselect a configured
address when it appears in the original message's To or Cc header.

In **Accounts → Edit → Sending identity**, enter additional From addresses in
**Email Alias**, separated by commas. Incoming mail for these
addresses still arrives in the account's normal Inbox.
Your mail provider must permit sending from each additional address.

A new message starts from your default account — the one marked `★ [default]`
in **Accounts**. Set it by highlighting an account there and pressing `Space`.
Replies and forwards ignore the default and use the account the message
arrived on. Without a default, a new message starts from the first account in
your config.

After delivery, TideMail saves a copy to the sending account's server-side Sent
folder. Submission allows up to ten minutes for attachment uploads; connection
and authentication setup remain bounded to 30 seconds. Multipart Sent copies use
the same boundaries as the submitted message.
Gmail already files SMTP submissions itself, so TideMail does not append
a duplicate there. Other providers use the server's `\Sent` folder flag, with
common names such as `Sent`, `Sent Items`, and `INBOX.Sent` as fallbacks.

TideMail waits five seconds before sending by default. Press `Ctrl+Z` during
that window to cancel delivery and reopen the draft. Change the delay under
Settings → Editor, or set it to `0` to send at once. `Ctrl+Z` never cancels a
scheduled send or one waiting to retry, so it stays free for undoing your latest
action; edit or delete those from the Outbox.

The **Outbox** has a row of its own in the accounts pane, under the Unified
Inbox — outgoing mail spans accounts the same way. Its badge counts the sends
that need you; a message passing through on its way out adds nothing to it.
Resting on the row lists what is waiting and why, and `Enter`, `Space`, or `O`
from anywhere opens the Outbox itself, where `r` retries a failed message and
`e` moves an unsent one back into compose.

The row is a doorway rather than a folder: the message pane previews it, but
archiving, starring and the other folder keys do not apply to a message that
has not been sent yet.

A send that fails does not go quiet. The status bar reports it — `retrying 1 in
Outbox` while automatic retries run, then `1 failed send in Outbox (2m)` once
they are spent — and keeps reporting it until the Outbox has nothing left
needing you. A message still inside its undo window is not a failure and says
nothing.

The time in brackets is how long that message has been waiting, which is what
tells you whether the warning is about the message you just sent or one that
has been stuck since yesterday. Both look the same otherwise.

A delivery interrupted mid-flight, which TideMail finds when it starts up
again, reads `1 unconfirmed send in Outbox` instead. That wording is the point:
the server may have taken the message before the connection went, so it is not
a failure and TideMail will not retry it on its own. Check Sent mail before
you retry one by hand.

Every attempt takes the default sending address from the account as it stands
at that moment. A queued message explicitly sent from an additional address
keeps it while that address remains configured. If a send failed because the
account's default **From** was wrong, correcting it and pressing `r`
is enough — the queued message does not have to be rewritten.

Failed deliveries retry after one minute. The maximum attempt setting includes
the first try; it defaults to `3`, and `1` disables automatic retries. An
interrupted delivery is marked uncertain because the server may have accepted
it. Check Sent mail before manually retrying an uncertain message, with `r`;
editing one with `e`/`enter` asks the same way, since it gives up the record
that an unconfirmed delivery existed. A send that
is still running, such as a large upload, is left alone by a second TideMail or
`tidemail outbox process` for 15 minutes before it is treated as interrupted.

### What happens when you press send

```mermaid
flowchart TD
    A["Send"] --> B{"Undo window<br/>5 s by default"}
    B -->|Ctrl+Z| C["Back to the draft"]
    B --> D["Deliver"]
    D -->|accepted| E["Copy saved to Sent<br/>(Gmail files it itself)"]
    D -->|failed| F["Retry after 1 minute<br/>3 attempts by default"]
    F --> D
    F -->|attempts used up| G["Failed send in Outbox<br/>r retry, e edit"]
    D -->|interrupted| H["Uncertain: check Sent<br/>before retrying"]
```

When replying, the quoted original is editable text inside the message body;
there is no separate expand/collapse control in compose.

The compose window expands with the terminal up to 110 columns and 48 rows,
with the extra space available to the message editor. The header fields carry
their own labels, so there are no group titles above them.
With **Mouse support** on, click a footer hint such as `Alt+M Maximize` to press
its key.

The compose body is Markdown. It is sent as HTML, with the text you typed as the
plain-text part. The GitHub-flavored extensions work: pipe tables, `~~strikethrough~~`,
bare web addresses that become links, and `- [ ]` task lists (shown as checkboxes,
which some mail programs hide).
HTML tags you type or quote are not interpreted: they arrive as the text you see.

The footer is always three rows, so the message body never changes height as
focus moves, Find opens, or a status message appears. The first row shows state:
the Vim mode or command line and status messages on the left, and the PGP
**Sign**/**Encrypt** toggles (`●` on, `○` off) and the `⁂ sig` marker on the
right. The second row holds the message actions and never changes with focus:
Send, Commands (`Ctrl+P` opens the command palette), Sender, and Templates. The
third row starts with Cancel, then Grammar and Spell, which work from any field
and stay in place, followed by the focused field's keys as a group — Find,
Copy, and Cut in the body, or Pick sender on From. With Vim keys on, the body's
keys follow the Vim mode instead: `/` find, `y` yank, `p` put, and `u` undo in
Normal; `y`, `d`, and `c` in Visual; Run, `:w`, and `:q` on the command line;
none in Insert. Outside Normal, `Esc` is labeled Normal because it returns
there rather than cancelling. `Esc` always opens the last
row, here and in the sender picker and Find footers. Shortcuts show the
key in a rounded pill with the action beside it, lined up in columns; the Esc
pill uses the theme's error color and Send its success color. Rounded pills use
the same Nerd Font glyphs as rounded message tags; plain (VT52) themes use
bracketed keys instead. Narrow windows drop the least important hints rather
than wrapping; every shortcut stays listed in help (`?`) and the palette.

The standard editor is on by default. Use Shift with the arrow keys to select
text, `Ctrl+C`/`Ctrl+X`/`Ctrl+V` for the system clipboard, `Ctrl+Z`/`Ctrl+Y` for
undo and redo, and Ctrl with the arrow keys to move by word.

The compose body soft-wraps at word boundaries, falling back to character
wrapping for long words and URLs. It reflows when resized or maximized without
adding line breaks to your message or saved draft. Hard line breaks and blank
lines stay as entered. To wrap at the edge of the pane instead, turn off
**Settings → Editor → Wrap at word boundaries** (`compose_word_wrap = false`).

Press `Ctrl+F` in the compose body to open Find. Matches highlight as you type;
`Enter` or `F3` goes forward, `Shift+F3` goes backward, and navigation wraps.
Press `Ctrl+R` inside Find to show Replace and focus the replacement field
immediately. Press it again to hide Replace and return focus to Find. `Enter`
in Replacement changes the current match and advances, and `Alt+Enter` replaces
every match as a single undo step from either field. `Alt+C` toggles match case
and `Alt+R` toggles regex. Each pill shows its key (`Replace ⏎`, `All ⌥⏎`,
`Aa ⌥C`, `.* ⌥R`), so nothing needs Tabbing onto; `Tab`/`Shift+Tab` still cycle
the fields and pills if you prefer. Narrow windows drop the key labels from the
pills first. `Esc` closes
Find without closing compose or undoing replacements. Copy/cut operate on the
whole focused search field; paste inserts at its caret. Find takes over the
footer rather than the body: the Find row (and With row while replacing) sit
above the keys for the focused control, and the body keeps its full height. The
bar is compact: the inputs share one width (up to 40 columns), and the match
count sits above Replace with the `Aa`/`.*` toggles above All. Replace and All
are pills, dimmed when there is nothing to replace; a toggle that is on shows as
a tinted pill and one that is off as plain text. `No results` shows in the
theme's error color. Focus moves only the `▌` rail and the accent pill. In the
message, the current match is solid accent and the others are softly tinted,
leaving underlines to spell check. A regex or replacement error shows
in full on its own footer row. Long queries scroll to keep the input caret visible.

Search is literal and case-sensitive by default; use the `Aa` control to ignore
case. **Settings → Editor → Advanced regex search** (off by default;
`display.compose_search_regex`) reveals the optional `.*` toggle. Enabling the
setting does not activate regex. Regex uses Go syntax and supports replacement
captures (`$0` for the whole match, `$1`, `${name}`). Anchors `^` and `$` match
each logical line, independently of visual wrapping; `\A` and `\z` match the
whole document's boundaries. Use `(?-m)` to disable multiline mode explicitly.
For example, replacing `^> ` with nothing strips the quote prefix on every line.

In regex replacements, write `$$` for a literal dollar: replace `cat` with `$$5`
in `price cat` to get `price $5`. References to nonexistent capture groups show
an inline replacement error and block Replace and All without editing the draft.
Valid optional groups that did not participate in a match expand to empty.
Use `${1}suffix` for group 1 followed by text; `$1suffix` is a group name.
Invalid patterns also show an error and cannot replace text. In literal mode, replacement dollar signs and backslashes stay literal.
Empty queries cannot replace text. Searches cover the whole body, including
quoted text. In Vim Normal mode, `/` and `?` preview searches; Enter accepts,
Esc restores the prior position, and `n`/`N` repeat/reverse the search direction.
Vim `:s` and `:%s` substitution commands are not supported.

Enable Vim keys under Settings → Editor if you prefer modes, motions, counts,
operators such as `dw`, `cw`, and `dd`, and a command line. `:w` sends the
message, while `:q` cancels it.

Replies and forwards quote the readable text of an HTML message, not its markup,
and a forward keeps the original's attachments.

## Templates

Press `F6` in compose (the footer shows `f6 templates` in every field) to open
the template picker: canned replies you can insert at the cursor. The built-ins
are **Thanks**, **Got it**, **Out of office**, **Propose a meeting**, **Polite
decline** and **Follow up**. Choose one with `←`/`→` or `↑`/`↓` (the highlighted
template is previewed in the message area, tags shown as written) and press
`Enter` to insert it as one undo step. The subject is set only if it is empty.
Without an `F6` key, use **Insert template…** in the command palette.

- `e` edits the highlighted template in place: `Ctrl+S` saves it, `Esc`
  discards the edit. Editing a built-in saves your own copy, which replaces it.
- `n` saves the message you are writing as a new template: type a name and
  press `Enter`. Quoted text in a reply or forward is left out. Names can't
  repeat, start with `.`, or contain `/`, `\` or `:`.
- Tags are filled when you insert: `{first_name}` (first word of the first
  recipient's display name, or "there"), `{name}` (the full display name),
  `{my_name}` (the sending account's name) and `{date}` (today). Unknown tags
  stay as written.

Templates are plain files. Any `.md` or `.txt` file in the `templates` folder
next to `config.toml` (`~/.config/tidemail/templates`) is a template named after
the file without its extension, and a file named like a built-in replaces it.
A file may start with a `---` block holding `subject: ...`; the rest is the
body. Files over 64 KiB, hidden files and files that are not UTF-8 text are
ignored. `tidemail templates list` and `tidemail send --template NAME` use the
same templates; see the [CLI reference](CLI-reference).

---

[Source in TideMail at `8c8e0ca`](https://github.com/allisonhere/tidemail/blob/8c8e0ca3ec198078667d704724d078e1fc1497a6/docs/guide.md)
