Holocron's reports are only as good as what goes in. These routines keep
capture cheap and make the reports worth reading. Take what suits you.

## Through the day: capture as it happens

The goal is one line, a few seconds, at the moment something happens. Don't
write it up properly; write enough that future you knows what it was.

```bash
holocron add "Win: rollback script works on staging +deploy"
holocron add "Decision: stay on Postgres 16 until the extension supports 17 +db"
holocron add "Problem: CI runners out of disk again +ci"
holocron add "Follow-up: ask Priya about the ARM quota"
holocron add "Note: retro moved to Thursdays"
```

Habits that pay off later:

- **Type the things that matter.** `Win:`, `Decision:`, `Problem:` and
  `Follow-up:` are what reports select on. Routine work can stay untyped.
- **Say why in decisions.** "Stay on Postgres 16 *until the extension supports
  17*" answers the question someone will ask in three months.
- **Use the same project names and tags.** Set up [aliases](Projects-and-Tags)
  for the projects you type most often.
- **Close the loop.** When a problem or follow-up is done, record how with
  `--resolves`, so the fix shows up as a win:

  ```bash
  holocron add "Moved CI caches to the shared volume" --resolves 14
  ```

- **Keep it open.** Leave `holocron` (the [interactive archive](Interactive-Archive))
  running in a terminal tab and press `a`, or bind `holocron now` to a hotkey
  in your terminal.

## End of the day: two minutes

```bash
holocron import git --projects --since today   # pick up your commits
holocron report day                            # skim what happened
holocron list --open                           # anything to close?
```

Fix up anything you'd want in the weekly update: change a type, add a
`staff` mark, resolve what's done.

Then write down what you'll do next. It's what you'd say at standup, and
it's waiting for you in the morning (see [Daily plan](Daily-Plan)):

```bash
holocron plan --carry 42 "Pen test remediation" "Review the ARM quota request"
```

## Weekly: the staff update

```bash
holocron report staff --ids --explain   # check what made it in, and why
holocron mark 31 staff                  # pull in anything missing
holocron report staff --format markdown -o staff.md --record
```

Paste `staff.md` wherever your team collects updates. `--record` remembers it
as sent, so next week `holocron report staff --since last` starts exactly
where this one ended, even if you send updates on irregular days.

Run on Monday morning, the staff update covers the week that just finished
(see [Timing the staff update](Reports#timing-the-staff-update)).

For people outside your team, mark entries `cross-team` as you capture them;
they get their own *For other teams* section.

## Before a one-on-one

```bash
holocron report one-on-one
```

It lists what you've marked `one-on-one`, your wins and decisions from the
last two weeks, everything still open, and *recurring friction*: tags or
projects with repeated problems or investigations. Mark things for the next
conversation as they come up:

```bash
holocron add "Feeling stretched across three projects" --type note --mark one-on-one
```

## Quarterly review

```bash
holocron report quarter --range last-quarter --format markdown -o q3.md
holocron list --range last-quarter --type decision
```

The quarterly report shows each project's active weeks, accomplishments,
decisions and anything marked `quarterly`, plus recurring themes from tags.
Mark the few things you'll want in the review as they happen
(`--mark quarterly`); three months later you won't remember which ones mattered.

## Answering "what did I do on…?"

```bash
holocron report day --date 2026-09-14
holocron search "access analyzer" --since 3m
holocron list --project aws --range 2026-08
```

## Several computers

Set up [sync](Sync) once and capture wherever you are. If your employer's
rules allow notes to come *in* but not go *out*, make the work computer
[receive-only](Sync#receive-only-computers).

## Looking after the archive

- Take a [backup](Backup-and-Restore) regularly, and keep one off the computer
  (encrypted).
- Run `holocron doctor` now and then; it names the latest backup in the
  backups folder, and warns when there are none.
- Archive finished projects (`holocron project archive …`) to keep lists short
  without losing history.
