# juju-qa

`juju-qa` is an agent skill for running QA and reviewing Juju PRs directly
from your terminal.

## What It Does

- Runs QA steps extracted from a Juju PR description
- Runs CI test suites from the `tests/` directory against existing controllers
- Reviews PRs with code insight and QA validation combined
- Investigates Juju issues/PRs to check if they've been fixed

## Repository Layout

```text
juju-qa/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── workflows.md
    └── environment.md
```

## Install

Install the skill into your local Copilot skills directory:

```sh
git clone <repo-url> ~/.copilot/skills/juju-qa
```

Or register an existing directory via `~/.copilot/settings.json`:

```json
{
  "skillDirectories": ["/path/to/juju-qa"]
}
```

Then reload inside a Copilot CLI session:

```
/skills reload
```

## First-Run Configuration

On first use, the skill creates `~/.config/juju-qa/config.sh` with a default
value. You can edit this file at any time:

```sh
JUJU_QA_REPORTS=~/wd/playgrounds/qa-reports
```

The skill always operates from the **current working directory** (your local
Juju repository checkout).

## Requirements

- `juju` CLI authenticated against at least one controller
- A local checkout of a `juju/juju` fork
- `make` available in the repo root (for binary installation)
- Optional: `juju_36` snap parallel instance for 3.6 migration testing

## Usage

```
Run QA for PR 22403
```

```
Help me review PR 22403 — run QA and give me code insight
```

```
Look at issue 22384 and give me whatever insight you got
```
