# Contributing to notify-deploy

Start with a small, reproducible example of the problem. Use synthetic data and a
local environment. You can contribute without a hosted Struct account.

## Make a change

1. Read [README.md](README.md), [action.yml](action.yml), [notify.sh](notify.sh)
   and the test suite in [tests/run.sh](tests/run.sh). Compare the current
   behavior with what users should be able to do. Preserve the action's
   documented guarantees: it uses only bash builtins, `curl` and coreutils (no
   `jq`, Python or Node runtime dependency), masks and protects `api-key`, never
   fails the caller's deploy unless `fail-on-error` is `'true'`, and keeps
   retries idempotent. For a new default, removed input or change to the public
   interface, discuss the trade-off with a maintainer before building it.
2. Keep the change focused. Add a regression test for a bug and check the
   failure path as well as the successful one. Update [README.md](README.md) and
   [action.yml](action.yml) descriptions in the same pull request when behavior,
   inputs, outputs or defaults change.
3. Run the local test suite from the repository root (requires `bash`, `curl`,
   `shasum` and `python3`; Python runs the mock Struct API):

```sh
bash tests/run.sh
```

The [test workflow](.github/workflows/test.yml) runs `bash tests/run.sh` on
Linux and macOS along with end-to-end jobs against the local mock server. For
behavior changes to the action, also verify against a real Struct API using a
manual run of [live smoke](.github/workflows/live-smoke.yml) and link the run in
the pull request.

## Before you push

Check that your commit email and co-author credits are suitable for publication.
You can use the noreply address in
[GitHub email settings](https://github.com/settings/emails). Keep private ticket
references out of branches, commits and pull requests. Never include deployment
keys, tokens, customer data or private logs in commits, comments or screenshots.

## Ask for review

Open a draft while work is in progress. When ready, mark the pull request ready
for review and request a maintainer. Describe what changed, why, how to
reproduce it, what you expected, what you saw and any limits. Include a
`## Live verification` section with the method, environment, steps and results
beyond unit tests and CI, or explain why it is not needed for changes limited
to documentation, tests, comments or formatting.

Reply in the relevant thread with the fix, evidence or reason you disagree, and
resolve conversations once addressed. A human code owner listed in
[CODEOWNERS](.github/CODEOWNERS) must approve every pull request before merge.
See [PR_REVIEW_POLICY.md](.github/PR_REVIEW_POLICY.md) for how automated PR
reviews work.
