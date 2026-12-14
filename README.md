# gated-deploy-lab

A small lab for observing how GitHub Actions environment approvals behave when several jobs
wait on the same environment, and for trying a "this job waits for that job" step.

Every job only sleeps and prints. Nothing is built or deployed.

- `gated.yml`: six units. Each unit is a `pick` job (its own environment) followed by a `run` job
  (one shared environment).
- `ordering.yml`: two units, `leader` and `follower`. The follower's `run` job waits until the
  leader's `run` job has succeeded, if the leader was picked in the same run.
