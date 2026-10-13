## Editing

```bash
holocron edit 42                                    # opens your editor
holocron edit 42 --type decision --tag architecture # or change fields directly
holocron edit 42 --text "New wording" --at "09:10"
holocron edit 42 --untag draft --no-project
```

With no field flags, `edit` opens the entry in the same
[editor form](Capturing-Entries#focused-capture) used for capture: fields above
the `---` line, text below. In the [interactive archive](Interactive-Archive),
`e` edits in a form and `E` in your editor.

## Report marks

```bash
holocron mark 42 staff important
holocron unmark 42 staff
holocron unmark 42 all
```

Marks say *where an entry should go*: `staff`, `one-on-one`, `quarterly`,
`important`, `cross-team`. See [Report marks](Reports#report-marks) for what
each one does. `m` in the interactive archive toggles them.

## Resolving problems and follow-ups

Problems and follow-ups are *open* until resolved. Open items appear in the
staff and one-on-one reports and in `holocron list --open`.

```bash
holocron resolve 42           # close a problem or follow-up
holocron resolve 42 --reopen
```

`x` in the interactive archive does the same.

### Recording how something was resolved

When the resolution is itself worth recording, capture it with `--resolves`
instead of `holocron resolve`:

```bash
holocron add "Engineering approved the ARM capacity" --resolves 42
```

This saves the new entry, resolves #42 at the new entry's time and links the
two: `holocron show 42` says "resolved … by #57", and `holocron show 57`
lists what it resolves. In reports the new entry reads "Engineering approved
the ARM capacity (resolves #42: ask about ARM capacity)" and cites both
entries, and it counts as completed work in the staff update and as a win in
the one-on-one whatever its type.

- `--resolves` is repeatable, so one entry can close several items.
- It works with `holocron now` and `add --editor`. In the editor it fills in
  the `resolves:` line, which you can also write yourself (`42, #43` or UIDs).
- It refuses an item that is already resolved, and then nothing is saved.
- `holocron resolve 42 --reopen` removes the link.
- Only a new entry can resolve items. Editing an existing entry can't add or
  change what it resolves.

In the [interactive archive](Interactive-Archive), select the open item and
press `X`. That opens a new entry with Resolves set to the item and its
project filled in: write what resolved it and press `Ctrl+S`. The `A` form
has the same Resolves field, so you can name several items there. If a
reference is wrong, the form stays open with your text so you can fix it.

## Deleting

```bash
holocron delete 42             # asks first
holocron delete 42 43 --yes    # scripts must pass --yes
```

In the interactive archive, `d` deletes (after `y`) and `u` undoes the last
delete. With [sync](Sync), deletes and undone deletes reach the other
computers too.

## Entry numbers

Entry numbers are never reused, even after deletion or a restore, so `#42`
written in a ticket last year can never silently point to a different entry.
Every entry also has a UID, which never changes and is what
[import](Export-and-Import#importing-a-json-export) and [sync](Sync) match on.
Commands accept `42`, `#42` or the UID.
