Your archive is a single SQLite file. Back it up.

```bash
holocron backup                               # to the backups folder
holocron backup --output ~/backups/holocron.db
holocron backup -o /mnt/usb/                  # a directory: timestamped name
holocron restore ~/backups/holocron-20261005-090000.db
holocron backup -o /mnt/usb/ --passphrase     # encrypted: holocron-<time>.db.age
holocron restore /mnt/usb/holocron-20261005-090000.db.age
```

## Backing up

`backup` uses SQLite's `VACUUM INTO`, which produces a consistent, compact copy
even while Holocron is running elsewhere (a plain file copy of a live SQLite
database with a write-ahead log is not safe). The copy is integrity-checked
before the command reports success, and an existing file is never
overwritten.

Without `--output`, backups go to the backups folder next to the archive
(`holocron config path` shows where). That protects you from mistakes, not from
losing the disk: copy backups somewhere else too.

Holocron does not schedule backups itself. To take one regularly, use your
platform's scheduler, for example a daily cron job:

```bash
0 18 * * 1-5  holocron backup -o ~/Backups/holocron/
```

or a Windows scheduled task:

```powershell
$action  = New-ScheduledTaskAction -Execute "holocron.exe" -Argument "backup -o $HOME\Backups\holocron\"
$trigger = New-ScheduledTaskTrigger -Daily -At 6pm
Register-ScheduledTask -TaskName "Holocron backup" -Action $action -Trigger $trigger
```

Old backups are not pruned automatically.

## Encrypted backups

A backup that leaves the computer, on a USB drive or in cloud storage, can be
encrypted with [age](https://age-encryption.org). Choose who can open it:

| Option | Opens with | Notes |
|---|---|---|
| `--passphrase` | the passphrase, asked for by `restore` | can't be combined with the others |
| `--ssh-key ~/.ssh/id_ed25519.pub` | `restore --ssh-key ~/.ssh/id_ed25519` | repeatable |
| `--sync-key` | nothing to type on a synced computer; elsewhere `--key` or `sync.key_command` | needs [sync](Sync); can't be combined with SSH keys |

To encrypt every backup, set `encrypt_to` in the [config](Configuration), and
use `--no-encrypt` to skip it once:

```toml
[backup]
encrypt_to = ["sync-key"]   # or ["passphrase"], or ["~/.ssh/id_ed25519.pub"]
```

A scheduled backup can't answer a passphrase prompt, so use `sync-key` or an
SSH public key in `encrypt_to` for unattended backups.

The copy is integrity-checked before it is encrypted. Encrypted backups are
standard age files, so `age -d` can open them too. **Keep whatever opens a
backup somewhere other than the backup itself**: without it the backup cannot
be recovered. Automatic backups are not encrypted; they stay next to the
archive.

The reasoning is recorded in
[ADR 0008](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/adr/0008-encrypted-backups.md).

## Restoring

`restore` refuses anything that is not an intact Holocron archive, shows what
it is about to replace, and asks for confirmation (`--force` when not at a
terminal). Before replacing anything it saves the current archive as
`holocron-pre-restore-<time>.db` in the backups folder, so a restore can be
undone by restoring that file. Backups from older Holocron versions are
migrated after restoring.

Close any running interactive archive before restoring.

## Automatic backups

Holocron also takes a backup on its own:

| When | File |
|---|---|
| Before upgrading an archive to a newer schema | `holocron-pre-migration-v<N>-<time>.db` |
| Before a restore replaces the archive | `holocron-pre-restore-<time>.db` |
| Before `import json` changes anything | a verified backup in the backups folder |

## Moving to a new computer

1. On the old computer: `holocron backup -o <somewhere you can reach> --passphrase`.
2. Install Holocron on the new one.
3. `holocron restore <file>.db.age`.

If you'll keep using both computers, set up [sync](Sync) instead.

## Manual recovery

The archive is an ordinary SQLite 3 file. If Holocron cannot open it:

1. Stop all Holocron processes.
2. Copy `holocron.db` together with `holocron.db-wal` and `holocron.db-shm`
   (if present) somewhere safe.
3. Run `holocron doctor`, or open the copy with the `sqlite3` shell and run
   `PRAGMA integrity_check;`. `.recover` in the `sqlite3` shell can salvage
   rows from a damaged file.
4. Restore the most recent good backup with `holocron restore`, or point
   Holocron at a copy with `--db`.

See also [Troubleshooting](Troubleshooting).
