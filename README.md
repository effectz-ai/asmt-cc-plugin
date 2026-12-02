# ASMT-CC-plugin

A Claude Code plugin marketplace (`effectz`) containing one plugin, `asmt` —
the Effectz.AI standard AI-assisted development workflow. Same `/asmt:*`
commands as v1, with a lighter flow: a real design conversation, small tasks,
subagent builds, and far fewer commits, tests and spec files.

## The flow

```mermaid
flowchart LR
  spec["/asmt:spec<br/>design you approve"] --> plan["/asmt:plan<br/>small tasks"]
  plan --> build["/asmt:build<br/>test, code, commit"]
  build --> verify["/asmt:verify<br/>gate + receipt"]
  verify --> land["/asmt:land<br/>PR with design + checks"]
  land --> merge(("squash<br/>merge"))
  build -.-> any["any time:<br/>/asmt:debug · /asmt:worktrees · /asmt:parallel"]
```

| Step | What it does | What it leaves behind |
|---|---|---|
| `/asmt:spec` | Reads the code, asks only questions that change what gets built, offers 2–3 approaches with a pick. Short design for a small change, full design plus a reviewer check for a project. You approve it; nothing is built before that. | `design.md` in `.asmt/work/<topic>/` — not committed |
| `/asmt:plan` | Small tasks with exact files, names and test steps. Tests only where the `tests` mode says so; untested work gets a *Check by hand* line. No docs task unless the design asks. | `plan.md` — not committed |
| `/asmt:build` | Per task: failing test, code, passing test, commit. Comments say why, never ticket ids. Progress is kept so a new session resumes. | One commit per task, plus review fixes |
| `/asmt:verify` | Clean tree, then `asmt-gate run`. Writes a receipt for HEAD and quotes its last line. | `.asmt/receipts/<sha>.json` — ignored |
| `/asmt:land` | Gates, pushes, opens the PR. PR body: summary, *Check by hand* checklist, and the design (with `docs: pr`). Suggests squash merge, deletes the topic folder. | One PR, one commit on `main` |

Any time: `/asmt:debug` (root cause before fixing), `/asmt:worktrees`
(isolated checkout), `/asmt:parallel` (independent problems across agents),
`/asmt:review` (get a review, or act on PR feedback), `/asmt:tdd`.

Opening a PR (`gh pr create`) is blocked until HEAD has a passing gate receipt.

## How `/asmt:build` runs

`/asmt:plan` asks which mode to use when it hands over.

```mermaid
flowchart LR
  brief["task brief"] --> impl["implementer<br/>subagent"] --> rev["task<br/>reviewer"]
  rev -- issues --> fix["fix loop<br/>(capped)"] --> rev
  rev -- clean --> next["next task"] --> brief
  next -. last task done .-> final["whole-branch<br/>review"]
```

- **Subagent mode** (thorough): a fresh implementer gets one task's brief and
  nothing else, a fresh reviewer checks it against the plan, the `tests` mode
  and the comment rule, and a fix loop runs until it is clean. After the last
  task one reviewer reads the whole branch.
- **Inline mode** (cheaper): the session builds every task itself; only the
  final whole-branch review is fresh.

Both keep the same progress ledger, so a build can switch modes or resume
after a break.

## Install

```
claude plugin marketplace add effectz-ai/asmt-cc-plugin
claude plugin install asmt@effectz --scope project
```

## Update

```
claude plugin marketplace update effectz
claude plugin update asmt@effectz
```

Restart Claude Code afterwards.

## Configure a target repo

Every repo needs `.asmt/config.yml` at its root. Set once by the team, never
argued per card.

```yaml
version: 2

docs: pr          # pr | repo
tests: focused    # strict | focused | light

verify:
  command: "npm test"      # whatever proves the repo is green
  timeout_seconds: 900
```

| Setting | What it does |
|---|---|
| `docs: pr` (default) | Design stays out of git and goes into the PR description. |
| `docs: repo` | Design committed to `docs/asmt/specs/YYYY-MM-DD-<topic>.md`. |
| `tests: strict` | Test-first for every behaviour change. |
| `tests: focused` (default) | Tests for business rules, bug fixes and branching logic; UI and glue checked by hand. |
| `tests: light` | Only bug-fix regressions and money or security rules. |

In every mode: one test per behaviour, at the cheapest level that proves it.

Add `.asmt/receipts/` to the repo's `.gitignore`. `.asmt/work/` ignores
itself.

### Moving from v1

Set `version: 2`, delete `modes`, `size_classes`, `default_size_class` and
`paths`. A v1 config makes every skill stop and say so. Old
`specs/changes/` folders are no longer read; delete them when you like.

### Git installed with Scoop

Claude Code only finds Git Bash in the standard install paths. Without it
every ASMT hook — including the PR guard — silently does nothing. Add this
under `env` in `~/.claude/settings.json`:

```json
"CLAUDE_CODE_GIT_BASH_PATH": "C:\\Users\\<you>\\scoop\\apps\\git\\current\\bin\\bash.exe"
```

## Develop

```
claude --plugin-dir ./plugins/asmt
```

## Test

```
tests/run-all
```

## Release

Bump `version` in `plugins/asmt/.claude-plugin/plugin.json` in every release
PR — installed copies only update when it changes. After merging:

```
claude plugin tag plugins/asmt
git push --tags
```
