The simplest form is all you need:

```bash
holocron add "Fixed the deployment issue"
```

Text can also come from stdin, which makes Holocron easy to call from other
tools:

```bash
echo "Fixed the deployment issue" | holocron add
```

![Adding entries with +project and #tag shorthand, then listing today's entries](https://raw.githubusercontent.com/Unscheduled-Maintenance/Holocron/main/docs/images/capture.gif)

## Metadata

Every entry may have a project, a type, tags and report marks. All of them
are optional.

| Flag | Meaning |
|---|---|
| `-p, --project NAME` | Project name or alias. Unknown projects are created on first use (Holocron tells you). |
| `--type TYPE` | One of `work`, `accomplishment`, `decision`, `investigation`, `problem`, `follow-up`, `note`. Unique prefixes and [aliases](#type-aliases) work: `--type dec`, `--type win`. |
| `-t, --tag TAG` | Repeatable or comma-separated. Tags are lower-cased and may contain letters, digits, `-`, `_`, `.`, `/` and `:`. |
| `--mark MARK` | Report mark: `staff`, `one-on-one`, `quarterly`, `important`, `cross-team` (see [Report marks](Reports#report-marks)). |
| `--resolves ID` | Resolve an open problem or follow-up and link it to this entry (see [Editing and resolving](Editing-and-Resolving#recording-how-something-was-resolved)). Repeatable. |
| `--at WHEN` | When it happened (see [Timestamps](#timestamps)). Default: now. |
| `-e, --editor` | Write the entry in your editor. |
| `--raw` | Store the text exactly as given (no shorthand parsing). |
| `--json`, `-q` | Print the saved entry as JSON, or only its ID. |

## Entry types

A type says what kind of record an entry is. It's optional, but it's what
lets reports pick out the entries that matter. Set it with `--type`, a
`Type:` prefix (see [Shorthand](#shorthand)), or the Type field in the TUI.

| Type | When to use |
|---|---|
| `accomplishment` | Something finished, shipped or fixed that you'd mention to others. Leads the staff update (Completed), the one-on-one (Wins) and the quarterly report. |
| `decision` | A choice made, ideally with the reason. Gets its own Decisions section in the staff, one-on-one and quarterly reports. |
| `problem` | Something broken, blocking or going wrong. Appears under Problems in the staff update, and stays **open** until resolved: open problems carry into every one-on-one report until then. |
| `follow-up` | Something to do, chase or check later. Stays **open** until resolved; open follow-ups appear under Coming up (staff) and Open follow-ups (one-on-one). |
| `investigation` | Digging into something before you know the answer. Kept out of the staff update unless marked; repeated investigations on the same tag or project show up as recurring friction in the one-on-one report. |
| `work` | Routine progress: reviews, maintenance, steady work on a task. Counted in week and quarter summaries, but left out of the staff update unless marked. |
| `note` | Context worth keeping that isn't work: meetings, ideas, things learned. Ranked lowest; never in the staff update unless marked. |
| *(none)* | Anything you don't want to classify. Treated much like `work`. |

Mark a problem or follow-up done with `holocron resolve <id>` (or `x` in the
TUI). Any entry can be pulled into a report regardless of type with a
[report mark](Reports#report-marks).

**Choosing a type.** If you'd say it out loud in a team update, it's an
`accomplishment`. If someone might later ask "why did we do it that way?",
it's a `decision`, and the reason belongs in the text. If it needs doing
later, it's a `follow-up`; if it's in your way, it's a `problem`. When unsure,
leave it untyped: you can change it later with `holocron edit <id> --type …`.

## Type aliases

Aliases are shorthand for a type. Two are built in: `win` for
`accomplishment` and `look` for `investigation`. They work anywhere you type
a type: `holocron add "Win: rotated the keys"`, `--type look`, filters such
as `holocron list --type win`, and the editor form's `type` field. Entries
always store and show the real type, so listings, reports and exports never
see the alias.

Add your own, or remove a built-in one, in the
[configuration file](Configuration):

```toml
[type_aliases]
ship = "accomplishment"
look = ""                    # removes the built-in alias
```

Aliases are matched exactly and ignore letter case. An alias may contain
letters, digits, `-` and `_`, and may not be a type name. `holocron config
show` and `holocron doctor` list the aliases in effect.

## Shorthand

Inside the entry text, `+project` and `#tag` set metadata quickly:

```bash
holocron add "Fixed S3 bucket policy +aws #security"
holocron add "+aws #security Fixed S3 bucket policy"
holocron add "Patched #security hole in the +aws account"
```

The rules are deliberately simple and predictable:

- A shorthand token is a word starting with `+` or `#` followed by a letter.
  `#123`, `C#` and `+1` are ordinary text.
- Tokens at the start or end of the text are removed from it. Tokens in the
  middle keep their word without the sigil, so the third example is stored as
  "Patched security hole in the aws account".
- Only one `+project` is allowed per entry. A `+project` may be a project's
  name or one of its [aliases](Projects-and-Tags).
- Text that begins with a type and a colon gets that type, and the prefix is
  removed: `Decision: keep weekly deploy windows` is stored as the decision
  "keep weekly deploy windows". This works for every type (`Work:`,
  `Accomplishment:`, `Decision:`, `Investigation:`, `Problem:`, `Follow-up:`,
  `Note:`), in any letter case, and for [type aliases](#type-aliases):
  `Win: shipped it` is stored as the accomplishment "shipped it". If
  `--type` names a different type, the prefix is treated as ordinary text
  and kept.

> **Quote text that contains `#`.** Bash, Zsh and PowerShell treat an unquoted
> word starting with `#` as a comment and silently drop it. Inside quotes it is
> safe. Use `--tag` if you prefer flags, and `--raw` to switch shorthand off
> for one entry (or `capture.shorthand = false` in the
> [config](Configuration)).

## Timestamps

`--at` says when something happened, if not now:

| Form | Example |
|---|---|
| A time today | `14:30`, `2:30pm`, `today 14:30` |
| A day and a time | `yesterday 16:00`, `2026-10-02 09:15` |
| A day alone (means noon) | `yesterday`, `2026-10-02` |
| Relative (minutes, hours, days) | `-90m`, `-2h`, `3h ago`, `-1d` |
| An exact instant | `2026-10-05T09:14:00+13:00` (RFC 3339) |

Times are stored in UTC and shown in your local timezone. Each entry also
records the UTC offset where it was captured, so the original wall-clock time
survives travel and daylight-saving changes. `clock = "12h"` in the
[config](Configuration) shows times as `2:30pm`.

## Focused capture

```bash
holocron now          # a one-line prompt: type, Enter to save, Esc to cancel
holocron now --editor # write the entry in $VISUAL / $EDITOR
holocron add          # with no text at a terminal, opens the same prompt
```

The editor form is a short document: fields (`time`, `project`, `type`,
`tags`, `marks`) above a `---` line and the entry text below it. Use the
editor for anything longer than a line: entry text may be Markdown (lists,
code, emphasis) and is rendered in `holocron show` and the
[interactive archive](Interactive-Archive).

[Which editor is used](Configuration#editor) is configurable.

## Capturing from other places

Because `holocron add` reads stdin and `-q` prints only the new ID, it is easy
to wire into other tools:

```bash
git log -1 --format=%s | holocron add --project infra --type work
id=$(holocron add -q "Problem: CI runners out of disk +infra")
holocron mark "$id" staff
```

For commits specifically, [Git import](Git-Import) does this properly, with
provenance and no duplicates. See also
[Scripting and shell integration](Scripting-and-Shell-Integration).
