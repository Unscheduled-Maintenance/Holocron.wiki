**Holocron is your personal work archive**: capture what you did in one line,
find it again with full-text search, and turn it into reports you can trust.
Everything lives in a local SQLite file you own.

![Holocron's interactive archive: browsing a week of entries with a Markdown detail pane, searching as you type, and generating a staff update](https://raw.githubusercontent.com/Unscheduled-Maintenance/Holocron/main/docs/images/tui.gif)

New here? Start with [Installation](Installation) and
[Getting started](Getting-Started), then see [Workflows](Workflows) for the
routines Holocron is built around.

## Using Holocron

| Page | What it covers |
|---|---|
| [Getting started](Getting-Started) | A ten-minute tour: first entries, finding them, a first report. |
| [Capturing entries](Capturing-Entries) | Types, `+project`/`#tag` shorthand, `Type:` prefixes, timestamps, the editor form. |
| [Browsing and searching](Browsing-and-Searching) | Listings, date ranges, filters and search syntax. |
| [Editing and resolving](Editing-and-Resolving) | Editing, report marks, resolving problems and follow-ups, deleting. |
| [Projects and tags](Projects-and-Tags) | Projects, aliases, repository paths, renaming tags. |
| [Daily plan](Daily-Plan) | Planning the next working day, carrying items over, the plan panel. |
| [Reports](Reports) | Day, week, staff, one-on-one and quarterly reports, and how items are chosen. |
| [The interactive archive](Interactive-Archive) | The TUI and every key. |
| [Workflows](Workflows) | Suggested daily, weekly and quarterly routines. |

## Your data

| Page | What it covers |
|---|---|
| [Export and import](Export-and-Import) | Markdown and JSON export; merging a JSON export back in. |
| [Backup and restore](Backup-and-Restore) | Verified backups, encrypted backups, restoring and manual recovery. |
| [Sync between computers](Sync) | Encrypted sync through OneDrive, Dropbox, iCloud Drive or a share. |
| [Git import](Git-Import) | Turning your commits into entries. |
| [AI-assisted reports](AI-Assisted-Reports) | The optional `--ai` rewrite, and exactly what it sends. |
| [Privacy and security](Privacy-and-Security) | What leaves your machine, and when. |

## Reference

| Page | What it covers |
|---|---|
| [Configuration](Configuration) | File locations, overrides and every setting. |
| [Scripting and shell integration](Scripting-and-Shell-Integration) | Completion, aliases, JSON output, exit codes. |
| [Troubleshooting](Troubleshooting) | `holocron doctor` and fixes for common problems. |
| [FAQ](FAQ) | Short answers to common questions. |

## In the repository

Design documents are versioned with the code:

- [Architecture](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/architecture.md)
  and the [architecture decision records](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/adr/README.md)
- [Threat model](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/security.md)
- [JSON export format](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/export-format.md)
  and [sync folder format](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/sync-format.md)

`holocron --help` and `holocron <command> --help` always describe the version
you have installed. If this wiki and the built-in help disagree, the help is
right; please [open an issue](https://github.com/Unscheduled-Maintenance/Holocron/issues).
