# CI optimization report

## Restart checklist

- [x] Read repository guidance, the four active workflows and their local dependencies. Inventory the baseline and check public Actions history.
- [ ] Gate Workers verification and isolate pull-request concurrency.
- [ ] Reuse whitelist preparation, cache dependencies and bound release and audit jobs.
- [ ] Validate all workflows and change scenarios, run the local checks and estimate savings.

## Baseline inventory

The baseline is `main` at `1fca168`. The unauthenticated Actions runs endpoint returned HTTP 403 for the runner IP's API rate limit, so the costs below are estimates from the workflow steps. Times are Linux runner minutes summed across jobs, with individual jobs rounded up for billing. The root README describes older Deno triggers. The entries below follow the workflow files and `docs/DECISIONS.md`.

| Workflow | Triggers | Job and runner | Verification and work | Estimated cost |
| --- | --- | --- | --- | --- |
| `deno-deploy.yml` | Manual dispatch | `deploy` calls pinned reusable workflow, whose `Deno Deploy` job uses `ubuntu-22.04` | Deno dependency install, build and full tests, recovery deploy, root, static asset and `/health` probes | 4–10 minutes |
| `npm-publish-client.yml` | Tags matching `client-v*.*.*` | `Build and Publish Client SDK` on `ubuntu-latest` | Frozen Bun installs, SDK bundle and declaration generation, public npm publish with its existing rebuild hook | 1–3 minutes |
| `update-whitelist.yml` | Sunday 00:00 UTC and manual dispatch with optional force | `setup` on `ubuntu-latest` | Submodule and Bun setup, Chainlist install and generation, root install, ten-chain matrix | 1–3 minutes |
| `update-whitelist.yml` | Same | Ten `update-and-test` jobs on `ubuntu-latest` | Repeat dependency setup and Chainlist generation, generate each chain's whitelist, require HTTP and WS entries, run live RPC checks, upload partial result | 2–6 minutes per chain, 20–60 total |
| `update-whitelist.yml` | Same | `finalize` on `ubuntu-latest` | Download and merge results, detect changes, commit/push and dispatch the deployment event when eligible | 1–2 minutes, 22–65 total per audit |
| `workers-deploy.yml` | Path-filtered main pushes and PRs, manual dispatch, whitelist repository dispatch | `check` on `ubuntu-latest` | Frozen Bun install, generated Wrangler bindings diff, Workers type check, Deno build/test/lint/format, Bun listener tests, all three workerd suites and Wrangler dry-run | 2–5 minutes |
| `workers-deploy.yml` | Same, with deployment restricted to non-PR events on main | `deploy` on `ubuntu-latest` | Reinstall and deploy the Workers candidate after verification | 1–3 additional minutes |

The baseline has no local composite actions. Whitelist maintenance is the largest recurring cost because each chain repeats setup before probing a distinct set of external endpoints. Workers is the sole PR workflow, and its workflow-level path filter currently omits all checks on unrelated PRs. Baseline `actionlint` 1.7.12 reported four ShellCheck findings in the whitelist workflow.
