### Is Holocron a task manager?

No. It records what happened, not what you plan to do. Follow-ups and
problems stay open until resolved so they aren't forgotten, but there are no
due dates, priorities or assignments. Projects are context, not boards.

### Do I have to use projects, types and tags?

No. `holocron add "text"` is a complete entry. Metadata makes reports sharper:
types decide what the staff update includes, projects group the week and
quarter reports, tags reveal recurring themes. Add it when it's cheap; fix it
later with `holocron edit` when it matters.

### What's the difference between a tag and a mark?

A tag says what an entry is *about* (`#security`). A mark says where it
should *go* (`staff`, `one-on-one`, `quarterly`, `important`, `cross-team`).
Tagging something `#staff` does nothing special. See
[Report marks](Reports#report-marks).

### Why isn't my entry in the staff update?

The staff update leaves out routine `work`, `investigation`, `note` and
untyped entries unless they're marked, and says how many it left out. Make it
an `accomplishment`, or `holocron mark <id> staff`. See
[When a report looks wrong](Reports#when-a-report-looks-wrong).

### Does Holocron use AI?

Only if you configure a provider and pass `--ai` to a report, and even then it
sends only the entries that report selected, after you confirm. Everything
else, including every report, works without AI. See
[AI-assisted reports](AI-Assisted-Reports).

### Why isn't the archive encrypted?

Full-disk encryption already protects it at rest, without a passphrase on
every command, and keeps it an ordinary SQLite file you can open with other
tools. What leaves the computer can be encrypted: [backups](Backup-and-Restore#encrypted-backups)
on request, and [sync](Sync) always. The reasoning is in the
[threat model](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/security.md).

### Can I put the archive in OneDrive or Dropbox?

Don't. A sync service copying a live SQLite file can corrupt it or produce
conflicting copies. Use [sync](Sync), which writes encrypted change files to
that folder and keeps the archive itself local.

### How do I move to a new computer?

[Back up](Backup-and-Restore#moving-to-a-new-computer) on the old one and
restore on the new one. If you'll keep using both, set up [sync](Sync).

### Why do my entry numbers have letters now?

You set up [sync](Sync). Each computer has a letter so `#12a` and `#12b` can't
be confused. Typing `12` still finds this computer's `#12a`.

### Will an entry number ever point to a different entry?

No. Numbers are never reused, even after deletion or a restore.

### Can I edit the archive with other tools?

You can *read* it with any SQLite tool; the schema is documented in the
[architecture notes](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/architecture.md).
Writing to it directly bypasses Holocron's checks, search index and sync, so
use the CLI (or `import json`) for changes.

### How do I get my data out?

`holocron export --format markdown` for something readable anywhere,
`--format json` for a [documented, versioned format](Export-and-Import). Or
copy the SQLite file.

### Which platforms are supported?

Windows, macOS and Linux, on amd64 and arm64. See [Installation](Installation).

### Where do I report a bug or ask for a feature?

[GitHub issues](https://github.com/Unscheduled-Maintenance/Holocron/issues).
Include `holocron version` and `holocron doctor` output; neither includes your
entry text.
