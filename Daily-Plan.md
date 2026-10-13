A plan is the list of things you mean to do on a working day: the "what I'm
doing tomorrow" part of a standup. Holocron keeps the current plan in view
until it's done. Added in 0.7.

## Writing a plan

```bash
holocron plan "Retire the Vagrant registry" "Pen test remediation +security"
holocron plan --for monday "Quarterly planning"
pbpaste | holocron plan          # one item per line; "*" and "-" bullets are removed
```

Each item becomes a follow-up planned for the **next working day**. Working
days come from `work_days` in the [configuration](Configuration) (Monday to
Friday by default), so a plan written on a Friday is for Monday. `--for`
takes `tomorrow` (the default), `today`, a weekday or a `YYYY-MM-DD` date,
which also covers planned leave.

Items take the usual `+project` and `#tag` [shorthand](Capturing-Entries), and
`--project`, `--tag` and `--mark` apply to every item.

## The current plan

```bash
holocron plan                    # the current plan, and the next one
holocron plan --json
```

**The current plan is the latest plan whose day has arrived.** If you're off
sick on Tuesday, Tuesday's plan is still the current one on Wednesday, until
a newer plan starts. A plan for a later day shows as "next" until its day
comes. Nothing is rewritten at midnight.

## Finishing and carrying over

Plan items are ordinary follow-ups: resolve them with `holocron resolve`, or
`x` in the interactive archive (`X` records what finished it as a new entry; see
[Editing and resolving](Editing-and-Resolving)).

An item left unfinished when a new plan starts drops off the plan but stays
open, so it still appears in `holocron list --open` (marked
`planned <day>`) and in the "Still open" and "Coming up" report sections.
There, `--explain` (or `w` in the archive) says which plan it came from.

To keep working on it, carry it over. It keeps its number and history:

```bash
holocron plan --carry 42         # move #42 onto the next working day's plan
holocron plan --carry all        # every unfinished item from the current plan
holocron plan --unplan 42        # take #42 off its plan; it stays open
```

Carrying is a choice made for each item, so each day starts with a fresh list.

## In the interactive archive

A panel under the header shows the current plan, with finished items struck
through and a count for the next plan.

| Keys | Action |
|---|---|
| `P` | Plan the next working day. First offers the current plan's unfinished items to carry over (`space` ticks, `Enter` continues), then takes new items one per `Enter`; `Esc` finishes. |
| `Tab` | Focus the plan panel; `Tab` or `Esc` returns to the list |
| `x` / `space` | (panel focused) Mark an item done or not done |
| `e` | (panel focused) Edit an item |

## Sync and export

`planned_for` syncs between computers and is included in JSON output and
exports. A computer running a version before 0.7 can still sync, and edits
made there never take an item off its plan. See
[ADR 0009](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/adr/0009-daily-plan.md).
