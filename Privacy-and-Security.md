## What leaves your machine

- Holocron never contacts a network service on its own. There is no
  telemetry, update check or crash reporting.
- Data leaves your machine only when you run `holocron report … --ai` with a
  configured provider, and only the entries that report selected, after you
  confirm. See [AI-assisted reports](AI-Assisted-Reports).
- Git import runs your local `git` and makes no network calls.
- With [sync](Sync) set up, encrypted copies of your entries are written to the
  folder you chose; whatever service syncs that folder carries them. Holocron
  itself still makes no network calls.

| Feature | What is written or sent | Where | Encrypted? |
|---|---|---|---|
| The archive | everything | your profile's data folder | no (use full-disk encryption) |
| Automatic backups | everything | next to the archive | no |
| `holocron backup` | everything | where you say | if you ask (`--passphrase`, `--ssh-key`, `--sync-key`, `encrypt_to`) |
| `holocron export` | the entries you filtered | where you say | no |
| Sync | everything, as change files | the sync folder | yes, with the sync key |
| `report --ai` | the entries that report selected | the AI provider (or your `base_url`) | in transit, over HTTPS by default |

## Protecting the archive

**The archive is not encrypted.** It is a plain SQLite file created with
owner-only permissions (0600 on macOS/Linux; on Windows it inherits your
profile's ACLs). Protect it with full-disk encryption (BitLocker, FileVault,
LUKS) if your entries are sensitive, and treat exports the same way.
[Encrypt backups](Backup-and-Restore#encrypted-backups) that leave the
computer.

## Secrets

- API keys are read only from environment variables and are never written to
  the archive, the config file or diagnostics.
- The sync key is kept in the operating system's keychain, or fetched with
  your `key_command`; it is never written to a plain file.
- Diagnostics and error messages do not reproduce entry text, so `holocron
  doctor` output is safe to paste into an issue.

## What to keep out of entries

Holocron is a work journal, not a password manager. Don't capture passwords,
tokens or keys in entry text: they'd sit unencrypted in the archive and its
exports, and could be sent to an AI provider if a report selected the entry.

## Threat model

[docs/security.md](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/security.md)
sets out what is protected, from whom, and why.
