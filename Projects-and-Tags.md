Projects and tags both group entries, in different ways:

- An entry has **at most one project**: the piece of work, team, client or
  system it belongs to. Reports group by project.
- An entry has **any number of tags**: themes that cut across projects, such
  as `#security`, `#oncall` or `#hiring`. The one-on-one and quarterly reports
  look for recurring tags.

Neither is required. Neither is a [report mark](Reports#report-marks): tagging
something `#staff` has no special effect.

## Projects

Projects are lightweight context, not a task manager. They are created the
first time you use one (`+name` or `--project name`; turn this off with
`capture.create_projects = false` in the [config](Configuration)), and can
have aliases for faster capture:

```bash
holocron project add "Chocolatey Infrastructure" --alias infra --alias ops --description "Servers and CI"
holocron add "Rotated deploy keys +ops"       # stored under Chocolatey Infrastructure
holocron project list                          # most recently active first
holocron project show infra                    # details and recent entries
holocron project edit infra --name "Infra Platform" --path ~/src/infra --url https://example.com
holocron project archive infra                 # hide from lists; entries are kept
holocron project unarchive infra
holocron project delete infra                  # entries are kept without a project
```

Search matches project names and aliases too, so `holocron search ops` finds
entries in *Chocolatey Infrastructure*.

Repository paths (`--path`) connect a project to Git repositories for
[Git import](Git-Import): commits from a repository under that path are filed
under the project, and `holocron import git --projects` imports from all of
them. Paths belong to one computer, so they are neither exported nor
[synced](Sync).

Archive projects you've finished with rather than deleting them: their entries
keep their project, so old reports still group correctly.

## Tags

```bash
holocron tag list                  # tags with usage counts
holocron tag rename sec security   # renames everywhere, merging if needed
```

Tags are lower-cased and may contain letters, digits, `-`, `_`, `.`, `/` and
`:`, so namespaced tags such as `#team/platform` or `#cve:2026-1234` work.
Renaming onto an existing tag merges the two.

A tag that is no longer on any entry disappears from `tag list`; there is
nothing to delete.
