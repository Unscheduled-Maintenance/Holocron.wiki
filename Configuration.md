Holocron works without a configuration file. Create one when you want to
change a default.

```bash
holocron config path    # file locations
holocron config show    # effective settings (defaults plus your file)
holocron config edit    # open the file in your editor, creating it with comments
```

## Storage locations

| | Windows | macOS | Linux |
|---|---|---|---|
| Config | `%APPDATA%\holocron\config.toml` | `~/Library/Application Support/holocron/config.toml` | `$XDG_CONFIG_HOME/holocron/config.toml` (`~/.config/…`) |
| Archive | `%LOCALAPPDATA%\holocron\holocron.db` | `~/Library/Application Support/holocron/holocron.db` | `$XDG_DATA_HOME/holocron/holocron.db` (`~/.local/share/…`) |
| Backups | `…\holocron\backups\` next to the archive | same | same |

On Windows the archive lives in the *local* (non-roaming) profile, because
SQLite files and roaming-profile sync do not mix. For the same reason, don't
put the archive itself in a OneDrive or Dropbox folder: use [sync](Sync), which
is built for that.

### Overrides

Highest priority first:

1. `--db PATH` / `--config PATH` flags
2. The `HOLOCRON_DB`, `HOLOCRON_CONFIG` and `HOLOCRON_DATA_DIR` environment
   variables
3. `database = "..."` in the config file

A config file named with `--config` or `HOLOCRON_CONFIG` must exist. Pointing
`HOLOCRON_DATA_DIR` and `HOLOCRON_CONFIG` at a scratch folder is a handy way to
try things without touching your real archive.

## Settings

All optional. These are the defaults unless noted:

```toml
database = "~/holocron/holocron.db"   # example; default is the platform location
editor = "code --wait"       # example; overrides $VISUAL / $EDITOR for Holocron
week_start = "monday"        # or "sunday"
clock = "24h"                # or "12h"
work_days = ["mon", "tue", "wed", "thu", "fri"]  # the "next working day" for plans

[capture]
shorthand = true             # +project / #tag parsing
create_projects = true       # create unknown projects on first use

[type_aliases]               # shorthand for entry types
win = "accomplishment"       # built in
look = "investigation"       # built in; set to "" to remove

[reports]
max_items = 8
staff_range = "this-week"
staff_early_days = 1         # on the first day of the week, staff covers last week (0 = off)
one_on_one_range = "14d"
open_lookback = "90d"        # how far back open problems and follow-ups are collected

[tui]
default_range = "this-week"

[git]
author_emails = []           # extra addresses whose commits are yours

[sync]
key_command = ""             # prints the sync key, e.g. "op read op://Private/Holocron/sync-key"
auto = true                  # sync before and after every command

[backup]
encrypt_to = []              # encrypt "holocron backup": "passphrase", "sync-key" or SSH .pub files

[ai]
provider = ""                # "anthropic" to enable --ai
model = ""                   # default for anthropic: claude-opus-5-5
api_key_env = ""             # default for anthropic: ANTHROPIC_API_KEY
base_url = ""                # optional proxy or gateway
```

Unknown settings are reported as errors rather than ignored, so a typo can't
silently do nothing.

| Section | More detail |
|---|---|
| `[capture]`, `[type_aliases]` | [Capturing entries](Capturing-Entries) |
| `work_days` | [Daily plan](Daily-Plan) |
| `[reports]` | [Reports](Reports) |
| `[tui]` | [The interactive archive](Interactive-Archive) |
| `[git]` | [Git import](Git-Import) |
| `[sync]` | [Sync between computers](Sync) |
| `[backup]` | [Backup and restore](Backup-and-Restore#encrypted-backups) |
| `[ai]` | [AI-assisted reports](AI-Assisted-Reports) |

## Editor

The editor is chosen from `editor`, then `$VISUAL`, then `$EDITOR`, then
`notepad` on Windows or `editor`/`nano`/`vi` elsewhere. Editor commands may
include arguments and quoted paths (`"C:\Program Files\Editor\ed.exe" --wait`).

GUI editors must wait for the file to be closed before returning, usually with
a flag: `code --wait`, `subl --wait`, `notepad++ -multiInst -nosession`.

## Time

Times are stored in UTC and shown in your local timezone (`--utc` shows and
interprets times in UTC). Each entry also records the UTC offset where it was
captured, so the original wall-clock time survives travel and daylight-saving
changes.

## Environment variables

| Variable | Effect |
|---|---|
| `HOLOCRON_DB` | Archive path. |
| `HOLOCRON_CONFIG` | Config file path. |
| `HOLOCRON_DATA_DIR` | Folder for the archive and backups. |
| `VISUAL`, `EDITOR` | Editor, when `editor` isn't set. |
| `NO_COLOR` | Turn off colour. |
| `HOLOCRON_LEGACY_INPUT=1` | Don't switch Windows Terminal to win32-input mode (see [The interactive archive](Interactive-Archive#windows-terminal-and-esc)). |
| *(named by `ai.api_key_env`)* | The AI provider's API key. |
