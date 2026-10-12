## Shell completion

Completion is optional. Holocron completes commands, flags, project names,
tags, entry IDs, types, marks and range expressions.

```bash
# Bash (current session; add to ~/.bashrc to keep)
source <(holocron completion bash)

# Zsh (once; ensure compinit runs in ~/.zshrc)
holocron completion zsh > "${fpath[1]}/_holocron"

# Fish
holocron completion fish > ~/.config/fish/completions/holocron.fish
```

```powershell
# PowerShell (add to $PROFILE to keep)
holocron completion powershell | Out-String | Invoke-Expression
```

## Aliases

Handy, not required:

```bash
alias h='holocron'
alias hn='holocron now'
alias ha='holocron add'
```

```powershell
Set-Alias h holocron
function hn { holocron now @args }
function ha { holocron add @args }
```

## Output for scripts

- Output written to a pipe or file contains no colour or decoration;
  `--color always|never` overrides detection and `NO_COLOR` is honoured.
- Hints and confirmations go to stderr; data goes to stdout.
- `--json` is available on `add`, `list`, `today`, `week`, `yesterday`,
  `search`, `show`, `edit`, `mark`, `project list/show`, `tag list`,
  `backup`, `doctor`, `config path` and `import git`; reports and exports use
  `--format json`. Entries always have the shape documented in
  [docs/export-format.md](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/export-format.md).
- `holocron add -q` prints only the new entry's ID.
- Destructive commands never prompt without a terminal: `delete` needs
  `--yes`, `restore` needs `--force`, `sync off` needs `--yes`.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Something failed (database, filesystem, network, failed check) |
| 2 | Invalid usage or input (unknown flag, bad date, unknown type, missing confirmation) |
| 3 | Not found (entry, project or tag) |
| 130 | Interrupted |

## Examples

Count this week's accomplishments (with [jq](https://jqlang.org)):

```bash
holocron list --range this-week --type accomplishment --json -n 0 | jq length
```

Capture from another tool and mark the result:

```bash
id=$(echo "Problem: nightly build failed +ci" | holocron add -q)
holocron mark "$id" staff
```

Write a Markdown staff update to a dated file every Friday:

```bash
holocron report staff --format markdown -o "staff-$(date +%F).md"
```

Open problems as PowerShell objects:

```powershell
holocron list --open --json -n 0 | ConvertFrom-Json
```

Check `holocron <command> --json` output once before relying on a field name;
the [export format](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/export-format.md)
is the stable contract.
