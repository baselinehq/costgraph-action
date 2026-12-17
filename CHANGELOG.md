# Changelog

## Unreleased

- `route`: a job whose label after `||` is an expression, such as `matrix.os`, now keeps the runner that expression gives. Before, every leg of a matrix over several operating systems was sent to one runner chosen for the `default` label, so macOS and Windows legs could run on Linux.
- `usage`: new action that measures the CPU, memory, disk and network of the job it runs in and reports it to CostGraph AutoPilot for CI, for runners AutoPilot did not launch. Put it first in the job with `permissions: id-token: write`. Linux x64 and arm64; it never fails the job.
- `route`: new input `pin` limits AutoPilot to the listed providers, runner labels or provider sizes such as `beam:sandbox-8c-32g`. The policy picks the best of them; the default label is used only when none fits.
- `route`: with `jobs` empty, routes every job whose `runs-on` reads the routing job's `runners` output, taking the label after `||` as that job's default. The `jobs` input is no longer needed and still overrides when set.
- `route`: waits up to 12 seconds for CostGraph AutoPilot before using the default labels, instead of 3.
- `route`: sends each job's `name:` from the workflow file so AutoPilot finds the job's past runs, which GitHub records under that name. The routing job needs `contents: read`; without it jobs are matched by their key as before. New input `github-token`.
- When the organization's CostGraph trial has ended and billing is not set up, `route`, `ci-cost` and `terraform-cost` fail the job with a link to set up billing, even with `fail-on-error: false`. Every other `route` failure still uses the default labels.
- `route`: new action for CostGraph AutoPilot for CI. It outputs the runner label for each job and falls back to the job's default label whenever AutoPilot cannot answer.
- Every action can sign in with GitHub OIDC (`permissions: id-token: write`) instead of a stored API key; `api-key` is now optional in `ci-cost` and `terraform-cost`, and an explicit `api-key` still wins.
- A `v0` tag follows every 0.x release; use `@v0` to get fixes without editing the workflow.
- The setup step prints a notice in the run log when a newer action release is available than the pinned one.
- `terraform-cost`: an Infracost pricing error, such as an API key without `pricing:read`, now fails the review step instead of posting a $0 estimate.
- `terraform-cost`: resources that already exist are priced from your bill when the API key can read it (`focus:read`). Needs a CostGraph CLI that supports `cost output --plan`; older versions keep estimates.
- `ci-cost`: comments what a pull request's CI runs have cost so far, from the CI runners reported to CostGraph. Needs CostGraph CLI newer than v0.7.0.

## v0.0.2

- `terraform-cost`: the estimate is available as a file. New output `estimate-path`, new inputs `output-path` (where to write it) and `artifact-name` (upload it as a workflow artifact you can download from the run).

## v0.0.1

First release of the CostGraph GitHub Actions.

- `terraform-cost`: estimates the monthly cost of one or more Terraform plans on any
  cloud, with same-shape alternatives at other providers, in one pull request
  comment that is updated in place, plus the job summary.
- Root action (CostGraph CLI setup): installs the CostGraph CLI, and optionally
  Infracost wired to CostGraph pricing, with checksum verification.
- Outputs `total-monthly-cost`, `previous-monthly-cost`, `diff-monthly-cost` and
  `comment-url`.

### Breaking changes from the EC2-only preview

- The pull request review moves to `baselinehq/costgraph-action/terraform-cost`
  and is built on the CostGraph CLI; the Node implementation is removed. The
  root action now only installs the CLI.
- Removed inputs: `base-plan-path`, `aws-region`, `operating-system`,
  `monthly-hours`, `minimum-monthly-savings`, `candidate-instance-types`,
  `comment-key`.
- `api-url` now defaults to `https://api.costgraph.ai`.
- Outputs `before-monthly`, `after-monthly`, `monthly-delta` and `complete` are
  replaced by `previous-monthly-cost`, `total-monthly-cost`, `diff-monthly-cost`
  and `comment-url`.
