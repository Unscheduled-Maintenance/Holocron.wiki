## Listings

```bash
holocron today            # today's entries, oldest first
holocron yesterday
holocron week             # this week (Monday start by default)
holocron list             # newest first, 50 at a time
holocron show 42          # one entry in full (also "#42" or its UID)
```

Entries are stored exactly as typed. `show` renders Markdown in the text
when writing to a terminal, and prints it unchanged when piped. It also shows
everything else Holocron knows about the entry: its metadata, where it came
from (for [imported](Git-Import) entries) and what it resolves or was resolved
by.

With [sync](Sync), entry numbers carry a computer letter (`#12a`). Typing `12`
finds this computer's `#12a` when there is no plain `#12`.

## Filters

Every listing accepts the same filters, and so do
[search](#full-text-search), [export](Export-and-Import) and, where they make
sense, [reports](Reports):

| Flag | Meaning |
|---|---|
| `-r, --range EXPR` | A whole period (see [Date ranges](#date-ranges)). |
| `--since EXPR` | Open-ended: from the start of `EXPR` until now, e.g. `--since 30d` |
| `--from DATE`, `--to DATE` | Inclusive calendar days, e.g. `--from 2026-09-01 --to 2026-09-30`. Each also accepts a range expression (`--from last-month` starts on the first day of last month). |
| `-p, --project NAME` | Any of these projects (repeatable). `-` means "no project". |
| `-t, --tag TAG` | Entries with **all** of these tags. |
| `--type TYPE` | Any of these types. |
| `--mark MARK` | Entries with any of these marks. |
| `--open` | Only unresolved problems and follow-ups. |
| `-n, --limit N` | Maximum results (`0` for no limit). |
| `--reverse` | Reverse the order. |
| `--json` | Machine-readable output. |

Some useful combinations:

```bash
holocron list --open                          # everything still open
holocron list --type decision --since 90d     # recent decisions
holocron list --project - --range this-week   # this week's entries with no project
holocron list --mark staff --range last-week  # what you flagged for the update
holocron list -n 0 --range 2026-Q3 --json     # a whole quarter, for a script
```

## Date ranges

| Expression | Meaning |
|---|---|
| `today`, `yesterday` | That day. |
| `7d`, `30d`, `2w`, `3m` | The last N days, weeks or months, *including today*. |
| `this-week`, `last-week` | Calendar weeks. |
| `this-month`, `last-month` | Calendar months. |
| `this-quarter`, `last-quarter` | Calendar quarters. |
| `this-year`, `last-year` | Calendar years. |
| `YYYY-MM-DD`, `YYYY-MM`, `YYYY-Qn` | A specific day, month or quarter, e.g. `2026-Q3`. |
| `all` | Everything. |

**Date ranges are inclusive of whole days** in your local timezone: `--to
2026-09-30` includes everything on 30 September. Weeks start on Monday unless
`week_start = "sunday"` is [configured](Configuration).

## Full-text search

```bash
holocron search cloudtrail
holocron search "access analyzer" --since 30d
holocron search --project aws --type decision
holocron search 'exporter restart -cloudflare'
holocron search "bucket +aws #security"
holocron search --tag security --from 2026-09-01 --to 2026-09-30
```

![holocron search security --since 30d, listing matching entries with their projects, types, tags and marks](https://raw.githubusercontent.com/Unscheduled-Maintenance/Holocron/main/docs/images/search.png)

Search covers entry text, project names and aliases, and tags:

| Syntax | Meaning |
|---|---|
| `word` | Words beginning with `word`, case- and accent-insensitive. Common English endings are relaxed, so `investigating` also finds `investigated`. |
| `"exact phrase"` | The words in that order (quote it for your shell as well). |
| `-word` | Exclude entries containing `word`. |
| `a OR b` | Either term. Terms are otherwise combined with AND. |
| `+project`, `#tag` | Filter by project or tag, as in capture shorthand. |

Results are newest first and show the matching fragment, highlighted at a
terminal. `--sort relevance` ranks by match quality instead. With no search
words, `search` is a filtered listing.

**Quoting a phrase for the shell.** The phrase quotes must reach Holocron, so
wrap the whole query in the other kind of quote:

```bash
holocron search '"access analyzer" -legacy'
```

PowerShell 7.3 and later pass that through unchanged too. Windows PowerShell
5.1 strips inner double quotes from native command arguments; escape them
there as `'\"access analyzer\" -legacy'`.

In the [interactive archive](Interactive-Archive), press `/` to search as you
type with the same syntax.

If search seems to miss entries you know are there, see
[Troubleshooting](Troubleshooting#search-misses-entries).
