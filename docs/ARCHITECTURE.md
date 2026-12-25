# Architecture

Read this before moving a module boundary, adding a dependency between modules or adding a component.

## Overview

`cubit` turns a benchmark run into a normalized record, compares it with a recorded baseline and reports
what moved. Baselines live in an orphan git branch of the repository being measured. The result is advice
for a person: a Markdown report, posted as a pull request comment in CI, and a trend dashboard.

## Code map

```mermaid
flowchart LR
  out[criterion output] --> criterion --> model
  model -->|record| gitstore --> state[(cubit-state branch)]
  state --> gitstore -->|baseline| model
  model -->|deltas| report --> md[Markdown]
  gitstore -->|history| dashboard --> html[standalone HTML]
```

| Where | Purpose | Depends on |
|---|---|---|
| `cmd/cubit` | every command; joins the other packages. `run.go` builds a `Run`, `update.go` self-updates | all of them |
| `internal/model` | `Run`, `Measurement` and `Delta`, and `Compare` | nothing internal |
| `internal/criterion` | reads criterion's output into measurements | `model` |
| `internal/gitstore` | stores and reads runs on the state branch through the `git` command | `model` |
| `internal/report` | renders deltas as Markdown | `model` |
| `internal/dashboard` | builds the history, puts it in the embedded page, and serves it | `gitstore` |
| `web/` | the dashboard's React source, built into one HTML file | the payload in `web/src/types.ts` |
| `action.yml` | the composite action other repositories use: everything around the binary that needs CI or GitHub | the released binary |

On the state branch, a run is `runs/<commit-sha>.json` and `index.json` lists every run.

## Invariants

- **Invariant:** a regression never fails a build. It is reported, and a person decides. (README, and the
  package comment of `internal/report`)
- **Invariant:** baselines and history live in a git branch, with no database and no hosted service.
  (README)
- **Invariant:** only default-branch runs are recorded. (package comment of `internal/gitstore`)
- **Invariant:** `gitstore` never checks out the state branch or touches the working tree.
  (`TestAppendReadLatest`)
- **Invariant:** a new record descends from the tip of the existing history, local or on `origin`, and
  keeps every earlier run. (`TestAppendBuildsOnOriginTrackingRef`)
- **Invariant:** a write to the state branch is a compare-and-swap: a concurrent update makes it fail
  and never overwrites. (package comment of `internal/gitstore`)
- **Invariant:** only `internal/criterion` knows criterion's file format. Everything after it works on
  `model.Run`. (package comment of `internal/model`)
- **Invariant:** `internal/dashboard/assets/index.html` is the build output of `web/`, never edited by
  hand. (`.github/workflows/ci-build.yml` rebuilds and compares it)
- **Invariant:** a release is made by merging the toleo release pull request on `main`. The repository does
  not do this yet; [#48](https://github.com/wardnet/cubit/issues/48) tracks it.
- **Invariant:** the dashboard is one self-contained file that works when opened from disk, with no
  request to another host. (`web/vite.config.ts`)

## Boundaries

- **git**: `internal/gitstore` starts the `git` command. It writes local refs only.
- **GitHub releases**: `cmd/cubit/update.go` and `scripts/install.sh` download from them without a token.
- **GitHub**: the binary holds no token. Fetching and pushing the state branch, publishing to Pages and
  posting the comment are steps of `action.yml`.
- **Network**: `cubit serve` listens for local viewing.

What crosses each and who is trusted is in the [threat model](THREAT_MODEL.md).

## Cross-cutting concerns

- **Failure**: a command returns its error and exits 1. The action turns a failed comparison, recording
  or push into a note, so the job goes on. A missing baseline reads as "every benchmark is new".
- **Two views of one result**: the comment and the dashboard group benchmarks by the first segment of
  their id and format values alike. `GroupKey` and `formatNs` in Go have counterparts in
  `web/src/data.ts`; change both together.
- **The dashboard payload** is declared twice, in `internal/dashboard/dashboard.go` and
  `web/src/types.ts`.
- **CI orchestration** is rendered by `gt` from `.gt-repo.yaml`. The `ci-build`, `ci-preflight` and
  `ci-test` workflows belong to this repository.

## What this is not

- Not a gate: it informs a decision and makes none.
- Not a benchmark runner: the action runs the command it is given, and `cubit` reads the output.
