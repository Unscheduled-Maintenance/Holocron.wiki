All reports are deterministic: no AI is involved unless you pass
[`--ai`](AI-Assisted-Reports). Selection uses explicit metadata (type, marks,
resolution, project, tags) and a few documented heuristics. Every item knows
which entries it came from: `--ids` shows their numbers and `--explain` shows
*why* each item was included.

```bash
holocron report day                        # today, chronological
holocron report day --date yesterday
holocron report week                       # this week, grouped by project
holocron report staff                      # concise team update (this week)
holocron report staff --range last-week --explain
holocron report one-on-one                 # last 14 days
holocron report quarter --range 2026-Q3
holocron report staff --format markdown -o staff.md
holocron report week --format json
```

![holocron report staff --ids --explain: completed work, decisions, problems and items for other teams, each with its source entry number and the reason it was included](https://raw.githubusercontent.com/Unscheduled-Maintenance/Holocron/main/docs/images/report.png)

## The reports

| Report | Default range | What it shows |
|---|---|---|
| `day` | today | Chronological timeline, then anything still open. |
| `week` | this week | One section per project, most significant work first; routine entries beyond the section limit are counted, not listed; open items last. |
| `staff` | this week (last week on the first day of the week; see [below](#timing-the-staff-update)) | Completed work, decisions, problems and investigations, what's coming up, and items for other teams. Routine work and notes are left out (with a count) unless marked. |
| `one-on-one` | last 14 days | Items marked for discussion, wins, decisions, open problems and follow-ups (looking back 90 days), and *recurring friction*: tags or projects with two or more problems or investigations. |
| `quarter` | this quarter | Per project: how many weeks it was active, accomplishments, decisions and marked items, plus a count of routine work; recurring themes from tags. |

Default ranges can be changed in the [config](Configuration)
(`reports.staff_range`, `reports.one_on_one_range`, `reports.open_lookback`).

## Options

| Option | Meaning |
|---|---|
| `--range`, `--since`, `--from`, `--to` | The period, as for [listings](Browsing-and-Searching#date-ranges). `--since last` is [special](#timing-the-staff-update). |
| `--date DAY` | The day for `report day`. |
| `-p, --project NAME` | Only these projects. |
| `-f, --format text\|markdown\|json` | Output format. Text is for the terminal; Markdown is for pasting into chat, email or a wiki; JSON is for scripts. |
| `-o, --output FILE` | Write to a file instead of stdout. |
| `--ids` | Show the source entry numbers for each item. |
| `--explain` | Show why each item was included. |
| `--max N` | Items per section (default `reports.max_items`, 8). |
| `--record` | Remember this report as sent (see below). |
| `--ai` | Rewrite the report with the configured AI provider (see [AI-assisted reports](AI-Assisted-Reports)). |
| `-y, --yes` | With `--ai` and `--output`, write without asking for review. |

## Timing the staff update

The staff update is often written at the start of the week, about the week
that just finished. So when its default range is `this-week` and you run it
on the first day of the week, it covers *last* week instead and says so at
the top. `reports.staff_early_days` sets how many days count as early (`1` by
default, `0` turns it off), and any `--range`, `--since`, `--from` or `--to`
wins.

To cover exactly what is new since the last update you sent, record the
report when you send it, and start the next one from there:

```bash
holocron report staff --record             # remember this update as sent
holocron report staff --since last         # everything since then
```

`--since last` starts where the last recorded report of the same kind ended,
or when it was recorded if that is earlier (a this-week update sent on
Wednesday covers nothing after Wednesday). It works for every report kind,
each remembering its own, and can be combined with `--to`. Generating a
report never records it unless you pass `--record`, and an `--ai` report is
recorded only once it is actually delivered.

## Report marks

Marks are explicit signals that an entry belongs in a report. They are
separate from tags on purpose: a tag describes *what* an entry is about; a
mark says *where it should go*. Tagging something `#staff` has no special
effect; marking it `staff` does.

| Mark | Effect |
|---|---|
| `staff` | Included in the staff update and ranked first in its section. |
| `one-on-one` | Listed under *To discuss* in the one-on-one report. |
| `quarterly` | Featured in the quarterly report. |
| `important` | Ranked above other items in every report. |
| `cross-team` | Gets its own *For other teams* section in the staff update. |

Mark while capturing (`--mark staff`) or later (`holocron mark 42 staff`, or
`m` in the [interactive archive](Interactive-Archive)). The reasoning behind
keeping marks separate is recorded in
[ADR 0005](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/adr/0005-report-marks.md).

## How items are chosen

- Types rank `accomplishment` > `decision` > `problem` > `follow-up`,
  `investigation`, `work` > untyped > `note`; marks outrank types.
- Three or more unmarked imported records (for example commits) from one
  source in a section are summarised as one item ("7 commits imported from
  git"), still listing every source entry.
- Sections are capped (`reports.max_items`, default 8); omissions are always
  stated, never silent.
- Counts appear only where they mean something: active days in a week, active
  weeks per project in a quarter, routine entries left out.
- An entry that [resolves](Editing-and-Resolving#recording-how-something-was-resolved)
  another counts as completed work in the staff update and as a win in the
  one-on-one, whatever its type.

## When a report looks wrong

| Symptom | Likely cause and fix |
|---|---|
| Something you did is missing from the staff update | It's `work`, `investigation`, `note` or untyped. Change the type (`holocron edit 42 --type accomplishment`) or mark it (`holocron mark 42 staff`). The report header says how many routine entries were left out. |
| A section says items were left out | The section hit `--max`. Raise it for this report, or mark the items that matter `important`. |
| An old problem keeps appearing in the one-on-one | It's still open. `holocron resolve 42`, or record the fix with `--resolves 42`. |
| The staff update covers last week | You ran it on the first day of the week. Pass `--range this-week`, or set `reports.staff_early_days = 0`. |
| Commits appear as one line | Three or more unmarked imported commits from one source are summarised. Mark the significant ones. |

See [Workflows](Workflows) for routines built around these reports.
