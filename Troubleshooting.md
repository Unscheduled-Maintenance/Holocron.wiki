## Start with `holocron doctor`

```bash
holocron doctor
holocron doctor --rebuild-index
holocron doctor --json
```

`doctor` checks the config file, database integrity, schema version, FTS5
availability, that the search index matches the entries, backups, sync, the
editor, `git`, and AI configuration. Each line is `ok`, `info`, `warn` or a
failure, with what to do next:

```text
ok    integrity         quick_check passed
ok    schema            version 4 (current)
ok    search index      in sync
warn  backups           none in …\holocron\backups; run `holocron backup`
info  ai                disabled (no ai.provider configured); nothing is ever sent anywhere
```

It never migrates or modifies the archive (except with `--rebuild-index`,
which regenerates the search index), and its output never includes entry
text, so it is safe to paste into an
[issue](https://github.com/Unscheduled-Maintenance/Holocron/issues).

## Capture

**Part of my entry disappeared.** An unquoted `#word` starts a comment in
Bash, Zsh and PowerShell, so the shell dropped everything from there on before
Holocron saw it. Quote the text: `holocron add "Fixed it #deploy"`.

**A word lost its `+` or `#`.** That's [shorthand](Capturing-Entries#shorthand):
a `+word` or `#word` in the middle of the text becomes the project or a tag,
and keeps the word. Use `--raw` to store text exactly as typed, or set
`capture.shorthand = false`.

**"more than one +project".** An entry has at most one project. Use a tag
for the second one, or `--raw` if the `+` was meant literally.

**An unexpected project was created.** A typo in `+project` creates a new one.
Fix the entry with `holocron edit <id> --project <right one>` and remove the
stray project with `holocron project delete <typo>`. Set
`capture.create_projects = false` to refuse unknown projects instead.

## Search

### Search misses entries

- Check the filters: a `--range`, `--project` or `--tag` from your command (or
  an active filter in the interactive archive, shown in its header) narrows
  results.
- Words match by prefix, so `deploy` finds `deployment`, but `ploy` finds
  nothing. Use a shorter word.
- Run `holocron doctor`. If the search index is reported out of sync, run
  `holocron doctor --rebuild-index`.

## Reports

See [When a report looks wrong](Reports#when-a-report-looks-wrong).

## The interactive archive

**Esc is slow on Windows.** Outside Windows Terminal, the console makes Esc
wait about 50 ms. Use Windows Terminal. If Holocron's win32-input mode causes
trouble with your terminal, set `HOLOCRON_LEGACY_INPUT=1`.

**Changes from the command line don't appear.** Press `Ctrl+R` to reload.

**The editor opens and the edit is cancelled straight away.** The editor
returned before you finished. GUI editors need a "wait" flag: `code --wait`.
See [Editor](Configuration#editor).

## Sync

| Message or symptom | What to do |
|---|---|
| Sync asks you to unlock | The key was rotated on another computer, or this computer's keychain lost it. Run `holocron sync unlock`. |
| Two computers have the same letter | Run `holocron sync relabel` on one of them. |
| Changes from another computer haven't arrived | Run `holocron sync status` on both: check when each last published, and that the sync service has finished copying. |
| Files are skipped as unreadable | Your sync service hasn't downloaded them yet (OneDrive Files On-Demand). Mark the folder *Always keep on this device*. |
| SSH unlock fails with 1Password's agent | The agent never releases the private key. Use `sync.key_command` instead. |
| Sync asks to be upgraded | Another computer uses a newer release with a newer folder format. Upgrade this one. |

See [Sync between computers](Sync).

## AI-assisted reports

`holocron doctor` reports whether the API key's environment variable is set
(without printing it). The variable must be set in the shell that runs
Holocron. If the provider fails, you still get the deterministic report and a
non-zero exit code.

## The archive won't open

1. Stop all Holocron processes.
2. Copy `holocron.db` together with `holocron.db-wal` and `holocron.db-shm`
   (if present) somewhere safe.
3. Run `holocron doctor`, or open the copy with the `sqlite3` shell and run
   `PRAGMA integrity_check;`. `.recover` in the `sqlite3` shell can salvage
   rows from a damaged file.
4. Restore the most recent good backup with `holocron restore`, or point
   Holocron at a copy with `--db`.

After a bad restore or migration, the automatic `holocron-pre-restore-…` and
`holocron-pre-migration-…` backups in the backups folder hold the archive as
it was just before. See [Backup and restore](Backup-and-Restore).

## Still stuck?

[Open an issue](https://github.com/Unscheduled-Maintenance/Holocron/issues)
with the output of `holocron version` and `holocron doctor`.
