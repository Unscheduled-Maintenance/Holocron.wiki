A short tour of the things you'll do every day. It assumes Holocron is
[installed](Installation).

## 1. Capture something

```bash
holocron add "Fixed the deployment issue"
```

That's a complete entry. Holocron records the time, gives it a number (`#1`)
and stores it. Nothing else is required.

Metadata makes entries more useful later, and shorthand keeps it cheap:

```bash
holocron add "Investigated an S3 bucket policy issue +aws #security"
holocron add "Decision: keep the weekly deploy window +infra"
holocron add "Win: shipped the new backup job +infra"
holocron add "Follow-up: ask platform about ARM capacity"
```

- `+aws` files the entry under the project *aws* (created on first use).
- `#security` tags it.
- `Decision:`, `Win:` and `Follow-up:` set the entry's type. Types are what
  let reports tell a finished piece of work from a passing note.

![Adding entries with +project and #tag shorthand, then listing today's entries](https://raw.githubusercontent.com/Unscheduled-Maintenance/Holocron/main/docs/images/capture.gif)

> Quote text that contains `#`. Most shells treat an unquoted `#word` as the
> start of a comment and silently drop the rest of the line.

Forgot to note something earlier? Give it a time:

```bash
holocron add "Paired with Sam on the flaky test" --at "yesterday 15:00"
```

[Capturing entries](Capturing-Entries) has the full syntax.

## 2. Find it again

```bash
holocron today
holocron week
holocron search s3
holocron search --project infra --type decision --since 30d
holocron list --open
```

`list --open` shows problems and follow-ups you haven't closed yet. Close one
with `holocron resolve <id>`, or record *how* it was resolved:

```bash
holocron add "Platform approved the ARM capacity" --resolves 4
```

See [Browsing and searching](Browsing-and-Searching) and
[Editing and resolving](Editing-and-Resolving).

## 3. Produce a report

```bash
holocron report staff
```

The staff update lists completed work, decisions, problems and what's coming
up, built only from your entries and their metadata. Add `--ids` to see which
entry each line came from and `--explain` to see why it was included. Other
reports:

```bash
holocron report day --date yesterday
holocron report week
holocron report one-on-one
holocron report quarter --range last-quarter
holocron report staff --format markdown -o staff.md
```

If something important is missing, mark it: `holocron mark 3 staff`.
[Reports](Reports) explains how items are chosen.

## 4. Try the interactive archive

```bash
holocron
```

Browse the week, press `/` to search as you type, `a` to add, `e` to edit,
`R` for reports and `?` for every key. See
[The interactive archive](Interactive-Archive).

## 5. Protect it

Your archive is one file on this computer. Take a backup now and then, and
encrypt any copy that leaves the computer:

```bash
holocron backup
holocron backup -o /mnt/usb/ --passphrase
```

Using more than one computer? [Sync](Sync) keeps them in step through a folder
you already sync.

## Next

- [Workflows](Workflows): habits that make the reports worth reading.
- [Configuration](Configuration): week start, 12-hour clock, editor, report
  defaults.
- [Scripting and shell integration](Scripting-and-Shell-Integration): tab
  completion and short aliases.
