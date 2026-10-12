AI is entirely optional, off by default, and never needed to retrieve, export
or summarise your records. Every [report](Reports) works without it.

```bash
holocron report staff --ai
holocron report week --ai -o week.md
```

## What happens

1. Holocron builds the normal deterministic report.
2. It tells you how many entries it will send, which IDs, and which provider,
   and asks you to confirm (`--yes` when not at a terminal).
3. It sends **only the entries that report selected** (their full text,
   project, type and tags) and asks for a tidier write-up that cites entry IDs
   like `[#12]`. It never sends the rest of the archive, and the model never
   searches it.
4. The result ends with a **Sources** list showing every selected entry,
   whether the text cited it, and a warning if it cited anything that was not
   supplied.

With `-o`, you see the text and confirm before it is written (`--yes` skips
that review). If the provider fails or declines, Holocron prints the
deterministic report instead and exits non-zero. With `--record`, the report is
recorded only once it is actually delivered.

Narrow what gets sent the same way you narrow any report: `--range`,
`--project`, `--max`. Run the report without `--ai` first, with `--ids`, to see
exactly which entries would go.

## Setting it up

In the config file (`holocron config edit`):

```toml
[ai]
provider = "anthropic"
model = "claude-opus-5-5"          # optional; this is the default
api_key_env = "ANTHROPIC_API_KEY"  # optional; the variable holding the key
base_url = ""                      # optional proxy or gateway
```

Then set the API key in that environment variable, for the shell you run
Holocron from:

```bash
export ANTHROPIC_API_KEY=...       # Bash / Zsh
```

```powershell
$env:ANTHROPIC_API_KEY = '...'     # PowerShell
```

The API key is read only from that environment variable. It is never stored
in the archive, the config file or logs. `holocron doctor` reports whether the
key is present without printing it.

## Why it works this way

Keeping the AI behind a narrow interface, fed only the entries a deterministic
report already chose, means the report is always explainable and the provider
sees as little as possible. The decision is recorded in
[ADR 0006](https://github.com/Unscheduled-Maintenance/Holocron/blob/main/docs/adr/0006-ai-provider-boundary.md).
See also [Privacy and security](Privacy-and-Security).
