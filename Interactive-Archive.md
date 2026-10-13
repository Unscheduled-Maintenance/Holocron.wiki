Run `holocron` (or `holocron tui`) in a terminal. The list opens on this week
by default (`tui.default_range` in the [config](Configuration)), newest first.
Wide terminals (110 columns or more) show the selected entry beside the list;
narrow ones open it on Enter. The layout adapts down to 30×8.

![The interactive archive at full width: the week's entries on the left and the selected entry, rendered as Markdown, on the right](https://raw.githubusercontent.com/Unscheduled-Maintenance/Holocron/main/docs/images/tui.png)

Everything the interactive archive does is also available from the command
line, built on the same code (see
[ADR 0004](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/adr/0004-cli-tui-boundary.md)).

## Keys

| Keys | Action |
|---|---|
| `↑` `↓` / `j` `k` | Move |
| `PgUp` `PgDn`, `Home` `End` / `g` `G` | Page, first, last |
| `Enter` | Open the full entry (`n`/`N` for next/previous inside it) |
| `a` | Quick add (shorthand works) |
| `A` | Add with every field in a form |
| `e` | Edit in a form (`Tab` between fields, `Ctrl+S` saves) |
| `E` | Edit in `$VISUAL`/`$EDITOR` |
| `d` | Delete (asks `y`/`n`) |
| `u` | Undo the last delete |
| `m` | Report marks (space toggles, Enter applies) |
| `x` | Resolve or reopen a problem or follow-up |
| `X` | Resolve a problem or follow-up with a new entry that records what resolved it (see [Editing and resolving](Editing-and-Resolving#recording-how-something-was-resolved)) |
| `/` | Search as you type (Enter keeps it, Esc cancels) |
| `p` `t` `y` | Filter by project, tag, type (type to narrow the list) |
| `o` | Only open problems and follow-ups |
| `r` | Choose a date range; `[` `]` step to the previous/next period |
| `P` | Plan the next working day (see [Daily plan](Daily-Plan)) |
| `Tab` | Focus the plan panel (`x` done, `X` done with a new entry, `e` edit) |
| `R` | Generate a report (see below) |
| `Ctrl+R` | Reload (after changes made from the CLI) |
| `?` | Keyboard help |
| `q` | Quit (from the list) · `Ctrl+C` quits from anywhere |

**Esc always means "back one level"**: it closes the open dialog or input; with
none open it leaves the entry or report screen; on the main list it clears
active filters. It never quits. A form with unsaved changes asks you to press
Esc a second time before discarding them.

## Reports in the archive

`R` opens the report screen for the current period:

| Keys | Action |
|---|---|
| `Tab` | Cycle report kinds (day, week, staff, one-on-one, quarter) |
| `[` `]` | Previous / next period |
| `i` | Show entry IDs |
| `w` | Show why each item appears |
| `s` | Save as Markdown |

The reports are the same as `holocron report`; see [Reports](Reports).

## Display

Entry text is rendered as Markdown in the detail view (emphasis, lists, code,
headings), using a dark or light palette to match your terminal. List rows
show the text as typed. Raw HTML is never interpreted, so text such as
`Vec<T>` or `<script>` is always shown.

When you have a [daily plan](Daily-Plan), it's pinned under the header,
with done items struck through and ticked (`✓`), and a count for the next
plan. It's hidden in very small terminals.

Active filters are always written out in the header (`project: AWS`,
`tag: #security`), the selected row has a `▌` marker, and open items say
`open`, so nothing depends on colour alone.

With [sync](Sync) set up, the archive publishes after each change you make in
it. Changes from other computers are merged when it starts; to pick up ones
that arrive while it is open, run `holocron sync` in another terminal and
press `Ctrl+R`.

## Windows Terminal and Esc

In Windows Terminal, Holocron switches the console to win32-input mode while
it runs, so Esc responds as quickly as any other key (other Windows hosts
make every Esc wait about 50 ms to rule out an arrow-key sequence). It is
switched off again on exit and while your editor is open. Set
`HOLOCRON_LEGACY_INPUT=1` to disable it.
