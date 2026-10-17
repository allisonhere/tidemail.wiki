# First run

Start TideMail with:

```bash
tidemail
```

Press `M` to open the account manager, then add your IMAP and SMTP details.
TideMail can discover common server settings from your email address. If your
provider requires an app password, create one before saving the account.

`Ctrl+S` and `Ctrl+T` check the form before anything connects, so a typo comes
back as a labeled field rather than a login failure. A rejected row turns red
and takes the cursor, with the reason on the status line; editing it clears the
mark. Both hosts are required and are hostnames, not URLs, paths, or
`host:port` pairs — the port belongs in its own field, where it must be a
number between 1 and 65535. Leave a port blank to take the standard one. On
the Gmail, Outlook, Yahoo, and iCloud
providers the **Email** row must be a full address; a **Custom** account's
**Username** is whatever your host issues, which need not be an address at all
— cPanel's `alice+example.com`, an Exchange `DOMAIN\alice`, a bare ISP login.
When it is not an address, the **From address** row becomes required: there is
no address to send as otherwise, and the form says so rather than leaving the
first send to be refused by the server.

Any field holding an address rejects `#` typed where `@` belongs —
`info#example.com`. On a Nordic layout `@` is AltGr+2 and `#` is Shift+3, and
nothing downstream can recover from the slip: `#` is legal inside an address,
so the value stays a perfectly good string that no server can route. An address
that really contains one, like `info#sales@example.com`, is untouched.

After you add an account, press `s` to sync the selected mailbox. Press `s` on
the Unified Inbox to sync every account's inbox, or `F` to sync all mailboxes.
With more than 10 folders, `F` first asks for confirmation, since syncing them
all can take a while.
When you stop on a non-inbox folder, TideMail silently refreshes it if its cache
is more than 15 minutes old. Scrolling past folders does not queue refreshes;
press `Enter` on a folder row when you want to fetch it immediately. Manual-only
accounts fetch no mail on their own, not even at launch: they refresh only when you explicitly use `Enter`, `s`, or `F`. (TideMail still lists their folders once at launch so the folder tree stays current.)
`sync_minutes` controls how an account refreshes on its own:

| Value | Meaning |
| --- | --- |
| `0` | Push — IMAP IDLE delivers mail as it arrives, plus a 30-minute safety poll |
| `N` | Poll every N minutes, with IDLE accelerating it |
| `-1` | Manual only — no polling and no background connection |

Push (`0`) is the default and the best choice for servers that support IDLE,
including Gmail. The safety poll exists because IDLE goes silent on a connection
that wedges without dropping, so push alone can stall with nothing to show for
it. Use `-1` if you want an account to refresh only when you press `s`.

---

[Source in TideMail at `65f889c`](https://github.com/allisonhere/tidemail/blob/65f889c491fd932b34bedac43c6a24ffc6739469/docs/guide.md)
