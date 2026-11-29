# workflow_run artifact-poisoning PoC (benign security research)

This is a **minimal, benign** reproduction of a GitHub Actions `workflow_run`
artifact-poisoning → untrusted-checkout → `npm ci` code-execution pattern, built
only to demonstrate the mechanism for a responsible vulnerability report.

- `Trigger` runs on `pull_request` and writes the PR's (attacker-controlled on a
  fork) `head.repo.full_name` + `head.sha` into an artifact.
- `Chained` runs in the privileged `workflow_run` context, reads that artifact,
  checks out the named repo@sha **without validation**, and runs `npm ci` — which
  executes the checked-out repo's npm lifecycle scripts.

The "attacker" repo used here prints a **benign canary** (no secrets exfiltrated,
no network calls). This repo touches no third-party infrastructure.
