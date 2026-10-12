## Export

```bash
holocron export --format markdown -o holocron.md
holocron export --format json -o holocron.json
holocron export --since 30d
holocron export --project aws --format markdown
```

Export accepts every [listing filter](Browsing-and-Searching#filters). Entries
are written oldest first.

- **Markdown** is grouped by month and day and readable without Holocron: each
  entry shows its time and text, then its ID, project, type (with open or
  resolved status), tags, marks and source. Good for reading, printing, or
  handing a period's notes to someone else.
- **JSON** has a versioned structure (`"format": "holocron.export/v1"`)
  documented in
  [docs/export-format.md](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/export-format.md).
  Times are UTC RFC 3339, and each entry also records the local time it was
  captured. The same entry shape is used by every `--json` option. Good for
  scripts, other tools, and moving entries between archives.

Exports are not encrypted. Treat them like the archive itself.

## Importing a JSON export

```bash
holocron import json laptop.json --dry-run  # see what would change
holocron import json laptop.json
```

`import json` merges a JSON export into the archive, for example to bring
entries over from another computer or to recover part of an archive.

- Entries and projects are matched on their UIDs, so importing the same file
  twice changes nothing.
- Where a record exists on both sides, each field keeps whichever version
  changed most recently.
- Entries deleted here after the export was made stay deleted.
- Projects with the same name are merged.
- An imported entry whose number is already used here by a different entry
  gets the next free number, and the change is listed.
- A verified [backup](Backup-and-Restore) is taken before anything changes.
- Repository paths are not imported, because they belong to the computer that
  made the export.

## Which one do I want?

| Goal | Use |
|---|---|
| Keep two or more computers in step continuously | [Sync](Sync) |
| Move everything to a new computer once | [Backup and restore](Backup-and-Restore) (an exact copy) |
| Bring some entries from one archive into another | `export --format json` with filters, then `import json` |
| Read or share your notes without Holocron | `export --format markdown` |
| Feed another tool | `export --format json` or any `--json` option |

For commits, see [Git import](Git-Import).
