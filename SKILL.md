---
name: juju-qa
description: >
  Use when asked to run QA for a Juju PR, review a Juju PR (code insight +
  QA), or investigate a Juju issue or PR. Handles the full QA workflow:
  extracting QA steps from the PR, running CI test suites with existing
  controllers, and producing a structured report.
---

# Juju QA Skill

Use this skill when the task involves running QA steps for a Juju PR, reviewing
a PR with code insight and QA validation, or investigating a Juju issue.

## First-Run Configuration

This skill relies on a small config file to store user-specific paths. Before
doing any work, check whether `~/.config/juju-qa/config.sh` exists.

**If the file does not exist**, create it with the default value:

```sh
mkdir -p ~/.config/juju-qa
cat > ~/.config/juju-qa/config.sh << 'EOF'
JUJU_QA_REPORTS=~/wd/playgrounds/qa-reports
EOF
```

Inform the user of the default and let them know they can edit
`~/.config/juju-qa/config.sh` at any time to change it.

**If the file exists**, source it at the start of any shell command block:

```sh
source ~/.config/juju-qa/config.sh
```

Use `$JUJU_QA_REPORTS` throughout. The skill always operates from the
**current working directory** (the local Juju repository).

## Workflows

Three supported workflows — see [references/workflows.md](references/workflows.md):

- **QA for a PR**: fetch PR → install binary → bootstrap controller → run QA steps → report
- **PR Review**: code insight + QA combined into one report
- **Investigate a PR or Issue**: check if already fixed, inspect local code, summarize

## Environment

See [references/environment.md](references/environment.md) for details on:

- Controller selection (MicroK8s vs LXD, `-l` flag for CI suites)
- Binary installation (`make install` vs `sudo make go-install && sudo make operator-update`)
- `juju_36` snap parallel instance for 3.6 migration testing

## Safety Rules

- Do not destroy controllers or models unless explicitly asked.
- Do not push commits or create PRs unless asked.
- On intermittent failures, note them and suggest re-running rather than
  treating them as permanent failures.
