# Showing that a change works

Use synthetic data and a local environment first. You can contribute without a hosted
Struct account. In the PR or a linked comment, explain how someone else can repeat the
check. Identify the commit SHA, relevant environment, commands and inputs. Compare the
expected result with what you observed. Include a failure case or boundary when relevant
and say what remains unverified.

An existing CI run can supply this evidence. Link the exact step and point to the assertion
or output demonstrating the behavior. For a change to docs, tests, comments or formatting
alone, explain why runtime proof is unnecessary and say what you checked.

## Pick the shortest useful example

| Change | What to show |
| --- | --- |
| Action script (`notify.sh`) or composite wrapper (`action.yml`) | Run `bash tests/run.sh` locally and confirm all CI jobs pass. For behavior changes, also run [live smoke](workflows/live-smoke.yml) against a real Struct API on the PR commit and link the run. |
| Inputs, outputs or defaults | Exercise valid, missing and invalid inputs (including `fail-on-error: 'true'` and `'false'`) and confirm `README.md` and `action.yml` match. |
| Minimal container / dependency constraints | Confirm `no-extra-tools` and `minimal-container` pass without `jq`, Python or Node in `notify.sh`. |
| Mock server or test harness (`tests/`) | Run `bash tests/run.sh` and link the CI test run showing the updated assertions exercised. |
| Review bot or policy (`.github/reviewer/`, `struct-review.yml`) | Run `python3 -I .github/reviewer/mapper.py check --root .`, `python3 -B -m unittest discover -s .github/reviewer` and `python3 -B .github/reviewer/test_trial.py`. For workflow or delivery changes, also run a live `STRUCT_REVIEW_MODE=feedback` pass in staging or on a disposable PR after merge following the [event delivery checklist](reviewer/README.md#verify-event-delivery) before enabling `approve`. |
| CI workflow | Link a workflow run that exercised the changed job or step and show its outcome. |
| Documentation only | Explain why runtime proof is unnecessary and note what you verified (for example links or command accuracy). |

## Run tests locally

From the repository root, run the action unit tests (requires `bash`, `curl` and `python3`
for the local mock server):

```sh
bash tests/run.sh
```

Run the reviewer checks and offline unit tests (requires Python 3.11 or newer):

```sh
python3 -I .github/reviewer/mapper.py check --root .
python3 -B -m unittest discover -s .github/reviewer
python3 -B .github/reviewer/test_trial.py
```

## CI checks

On every pull request, push to `main` and `merge_group` build:

- [test.yml](workflows/test.yml) (and [\_reusable-deploy.yml](workflows/_reusable-deploy.yml))
  runs all ten required checks on `main`:
  - `unit (ubuntu-latest)` and `unit (macos-latest)` (`bash tests/run.sh`)
  - `service-a / deploy-production` and `service-b / deploy-production`
  - `nested-composite`
  - `dispatch-override`
  - `job-status`
  - `minimal-container`
  - `never-breaks-deploys`
  - `no-extra-tools`
- [reviewer-tests.yml](workflows/reviewer-tests.yml) validates any engineering page mappings
  and runs the `.github/reviewer/` unit test suite.
- [live-smoke.yml](workflows/live-smoke.yml) is dispatched manually (`workflow_dispatch`)
  after changing action behavior to post real deploys against a Struct API using a
  non-monitored environment name.

## Share safe evidence

This repository is public. Use invented values and synthetic payloads. Remove deployment
keys (`sk-...`), tokens, headers, real customer or tenant identifiers, account IDs and
private links. Inspect logs and screenshots before posting. Keep sensitive reports out
of public threads.

If a dependency is unavailable, run the closest local simulation and say exactly what was
simulated. For live Struct API verification that requires `STRUCT_DEPLOY_KEY`, ask a
maintainer to dispatch [live smoke](workflows/live-smoke.yml) and link the sanitized run
tied to the commit SHA.

If a reviewer identifies a gap, reply in the thread with the missing scenario, result and
revision. Explain which earlier evidence still applies. The [review guide](REVIEW.md)
describes how to request another pass and resolve disagreements.
