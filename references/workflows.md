# Juju QA Workflows

## Workflow: QA for a PR

Given a PR number (e.g. `22383`):

1. **Fetch the PR** from `juju/juju` using the GitHub MCP tools.
2. **Read the "QA steps" section** of the PR description.
3. **Install the binary** (cheap if already built):
   - LXD/machine tests: `make install`
   - MicroK8s/k8s tests: `sudo make go-install && sudo make operator-update`
4. **Bootstrap a controller** of the appropriate type (lxd or microk8s) as
   required by the QA steps.
5. **Run the QA steps** — either manual shell commands from the PR description,
   or CI test suites (see below).
6. **Report results**: what passed, what failed, any errors encountered.

### Running CI test suites

Read `tests/README.md` in the repo to identify which suite to run. Common
pattern:

```sh
source ~/.config/juju-qa/config.sh
cd $JUJU_QA_REPO/tests && ./main.sh -v -l <controller> <suite> [test_name]
```

Full suite names are directory names under `tests/suites/`.

## Workflow: PR Review

Given a PR number:

1. **Fetch the PR diff and description** using GitHub MCP tools.
2. **Code insight**: summarize what changed and why; flag any concerns about
   where the fix was placed (e.g. wrong layer, missing test, unexpected
   complexity).
3. **Run QA** following the QA for a PR workflow above.
4. **Combine results** into a single report covering code quality and QA
   outcome.

## Workflow: Investigate a PR or Issue

Given a PR or issue number:

1. Fetch the PR/issue from GitHub.
2. Check whether the problem has been fixed on the current branch or another PR.
3. If relevant, inspect the local code to verify.
4. Summarize: confirmed fixed / still present / uncertain (with evidence).

## Report Format

Save CI reports to `$JUJU_QA_REPORTS/<identifier>.md` with:

```markdown
# QA Report: PR XXXXX / JUJU-XXXX

## Summary
<one paragraph>

## Tests Run
| Suite | Controller | Result |
|-------|-----------|--------|
| ...   | ...       | ✅/❌  |

## Failures
<list with error excerpts>

## Known Issues / Follow-ups
<list open issues, linked JIRA tasks, or GitHub issues opened>

## Actions Taken
<what was done, e.g. hacks applied, tasks created>
```
