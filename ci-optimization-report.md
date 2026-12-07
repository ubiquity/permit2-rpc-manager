# CI optimization report

## Restart checklist

- [x] Read repository guidance, the four active workflows and their local dependencies. Inventory the baseline and check public Actions history.
- [x] Gate Workers verification and isolate pull-request concurrency.
- [x] Reuse whitelist preparation, cache dependencies and bound audit jobs.
- [x] Cache SDK release dependencies and bound the release job.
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

## Workers verification and deployment

- Every PR starts the `changes` job, including draft PRs. It compares the PR head to its merge base with the event's base SHA. It uses full history and includes both paths in a move and paths deleted by the PR. An unavailable diff triggers the full check.
- The `check` job skips only when every path falls in the explicit list of documentation, client source/configuration, and independent maintenance files in the detector. Changes to the Workers workflow, other workflows, Actions code, shared workspaces/configuration, the whitelist, the Bun listener's chain constants, and unknown paths run the full check. Client package manifests still trigger verification because they participate in the root Bun workspace.
- Deno, Bun and workerd integration share server code, static assets, configuration and whitelist fixtures. There is no reliable file-to-test mapping for them, so relevant PRs and eligible main pushes run the complete existing gate. Main keeps a Workers-input path filter, with the shared workspace and configuration inputs added. Manual dispatch and the whitelist event still run the check. A successful check and the existing non-PR main ref condition are required for `deploy`.
- A newer run of the same PR cancels the previous one. Deployment events keep the existing repository-wide group with cancellation disabled. `check` and `deploy` use shallow checkouts and restore Bun downloads by lockfile and tool version. `check` also caches Deno downloads by the Deno lockfile and version. Install, compilation, generated file diff, tests, lint, format check and dry-run execute normally on a cache hit.

| Example changes | PR jobs | Main push jobs |
| --- | --- | --- |
| Only `docs/DECISIONS.md` | `changes` runs. `check` and `deploy` skip. | No run. |
| `packages/permit2-rpc-server/src/server.ts` | `changes` and full `check` run. `deploy` skips. | Full `check`, then `deploy` on success. |
| `.github/workflows/workers-deploy.yml` | `changes` and full `check` run. `deploy` skips. | Full `check`, then `deploy` on success. |
| Only `packages/permit2-rpc-client/src/client.ts` | `changes` runs. `check` and `deploy` skip. | No run. |

## Weekly whitelist

- `setup` still installs both dependency sets and runs the original Chainlist generator. It uploads `rpcs.json` once per run. All ten chain jobs consume that same fresh snapshot. The audit scripts use built-in and repository modules, so the chain jobs can use shallow checkouts without submodules or dependency installs.
- The ten chain jobs still generate a chain-specific whitelist, enforce nonempty HTTP and WS lists, run the live checks and upload individual results. `finalize` starts after all chain jobs succeed and can use a shallow checkout without submodules. The merged whitelist, push condition and repository dispatch are handled by the existing steps.
- The weekly schedule remains because Chainlist data and live provider availability change independently of Git. Manual dispatch remains available. Concurrency serializes runs on the same ref without interrupting an active push or audit. Setup caches dependency downloads using lockfile and Bun version keys.

## Releases and timeouts

- The SDK still builds and publishes on matching version tags with the original release command and package files. Its Bun download cache uses the workspace lockfile and Bun version. Concurrency is per tag with cancellation disabled, so distinct releases have separate groups.
- Deno recovery remains manual and non-cancelling. Its pinned reusable job already declares a 360-minute timeout. GitHub does not accept a caller-side `timeout-minutes` on a reusable workflow job.
- Local jobs have timeouts of 5 minutes for the change detector, 10 minutes for Workers verification, Workers deployment, SDK publication and whitelist finalization, 15 minutes for whitelist preparation and 20 minutes per live chain. These budgets include checkout, setup and network headroom.
