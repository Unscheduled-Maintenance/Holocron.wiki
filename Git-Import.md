Your commits already record much of what you did. Git import turns them into
entries, so they show up in listings, search and reports.

```bash
holocron import git --since 7d                 # the current repository
holocron import git --repo ~/src/infra --repo ~/src/site --since last-week
holocron import git --projects --since 30d     # every project repository path
holocron import git --since yesterday --dry-run
holocron import git --since yesterday --yes    # no prompt
```

## What gets imported

Holocron runs your installed `git` to find non-merge commits on local
branches authored by you: git's `user.email` in each repository, plus
`git.author_emails` in the [config](Configuration) and any `--author`. Set
`git.author_emails` if you commit under more than one address:

```toml
[git]
author_emails = ["me@work.example", "me@personal.example"]
```

At a terminal you choose commits from a checklist (all selected; `space`
toggles, `a` toggles all, `Enter` imports, `Esc` cancels). Without a terminal
the candidates are listed and nothing is imported unless `--yes` is given.

## What the entries look like

Imported entries are `work` entries whose text is the commit subject and
whose time is the author date. Each keeps its provenance: source `git`, the
full commit hash, a link when the remote is on GitHub, GitLab or Bitbucket,
and the import time (`holocron show` displays it).

- Re-running an import never creates duplicates, so overlapping ranges are
  safe.
- Entries get the project whose [repository path](Projects-and-Tags#projects)
  contains the repository, or `--project`.
- In reports, three or more unmarked imported commits from one source in a
  section are summarised as one item. [Mark](Reports#report-marks) or retype
  the commits that deserve their own line.

## Making it a habit

Connect each project to its repositories once:

```bash
holocron project edit infra --path ~/src/infra
holocron project edit site --path ~/src/site
```

Then one command at the end of the day (or week) picks up everything:

```bash
holocron import git --projects --since yesterday
```

Git import runs your local `git` only and makes no network calls.
