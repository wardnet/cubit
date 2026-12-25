# Threat model

Read this before writing, reviewing or triaging code that touches access, secrets, personal data,
logging, untrusted input or network exposure. To report a vulnerability, see [SECURITY.md](../SECURITY.md).

## What this is and where it runs

`cubit` ingests benchmark results, compares them with a recorded baseline and reports the change. It is a
command-line tool a developer runs on their own machine, and a composite GitHub Action (`action.yml`) that
other repositories run in their own CI. Nothing here is a hosted service. One command listens on a network:
`cubit serve`, on `127.0.0.1:7777` unless `--addr` says otherwise (`cmd/cubit/serve.go`).

## What we protect

1. The released binary and installer: `cubit update`, `scripts/install.sh` and the action run them on
   developers' machines and in other repositories' CI.
2. The tokens a consuming workflow gives the action: `github-token`, and `pages-token`, which can write to
   another repository.
3. The recorded baselines on the `cubit-state` branch.

## Who is trusted

- **The maintainers** of this repository, to merge and to release.
- **The person or workflow that runs `cubit`**, with the flags, environment and action inputs they set.
  `bench-command` is a command by design: the action runs it with `eval`.
- **The owner's own tools**, such as `gt` and `toleo`, which may run in CI at a moving version because they
  have the same owner. A third-party action or download must be pinned.
- **Dependabot's minor and patch updates**, which merge unread as long as the waiting period and the passing
  checks stay. A major update needs a person.
- **A dependency, once added**, in every job, its install scripts included, even where a job publishes or
  signs. Adding one means vetting it.

Trust in a party does not extend to the content of a change under review. That is untrusted whoever
wrote it, and so are forks, issue text and anything fetched from the network.

## Rules for code, credentials and releases

Every change must keep to these.

- A job that runs code from the branch it checks must never hold a token that can write. This covers branches
  of the same repository as well as forks, and benchmarks as well as tests. `GITHUB_TOKEN` counts.
- The action does not support `pull_request_target`.
- A stored secret may be used only through a GitHub environment that is protected to `main`. The per-job
  `GITHUB_TOKEN` is not a stored secret.
- A release must be signed.
- A release is made by merging the toleo release pull request on `main`, never by pushing a tag. The
  repository does not do this yet; [#48](https://github.com/wardnet/cubit/issues/48) tracks it.
- Asking for a version gives that version, the installer included. The installer part is tracked in
  [#49](https://github.com/wardnet/cubit/issues/49).

## Untrusted input

| Input | Enters at | Before it is used |
|---|---|---|
| Pull request branch names, commit SHAs and other event fields | `action.yml` | passed to a script through `env:`, never as an expression inside `run:`, and quoted there |
| Benchmark output, whose names the benchmarked code chooses, on the dashboard | `internal/criterion`, `internal/dashboard` | parsed as JSON; `dashboard.Render` encodes it before it goes inside a script tag, and React escapes it on the page |
| Benchmark, group and branch names in the pull request comment | `internal/report` | escaped for the place they are written to ([#50](https://github.com/wardnet/cubit/issues/50) tracks the names that are not) |
| Commit, branch and ref names given to git | `internal/gitstore` | passed as an argument list, with no shell |
| Release files | `cmd/cubit/update.go`, `scripts/install.sh` | verified before the binary is replaced |

## Entry points

| Entry point | Who can reach it | The check in front |
|---|---|---|
| `GET /` on `cubit serve` (`internal/dashboard/dashboard.go`) | anything that can connect to `--addr`, by default programs on the same machine | none: it is read-only and serves benchmark names, timings and commit SHAs |
| The action (`action.yml`) | the workflow that calls it | the calling workflow's triggers and permissions |
| A `v*.*.*` tag (`.github/workflows/release.yml`) | whoever can push a tag here | the build and tests run first; to be replaced as #48 describes |

## Logs, errors and telemetry

May be recorded: opaque internal IDs, benchmark names, timings, commit SHAs and branch names. A request or
user object may be logged only when redacted. IP addresses are allowed in server logs and audit records.

Never recorded: credentials, session and reset tokens, and contact details, email addresses included.

Every method that takes an ID assumes it is opaque, so that ID is safe to log. Passing an email address, a
name or another contact detail as an ID is the caller's error.

`cubit` sends no telemetry. Outside CI, a released build asks GitHub for the newest version at most once a
day (`maybeNudgeUpdate` in `cmd/cubit/update.go`).

## Mechanisms to reuse

- **Running git**: `git`, `gitEnv` and `showFile` in `internal/gitstore/gitstore.go`.
- **Putting data in the dashboard page**: `dashboard.Render`.
- **Replacing the binary**: `selfUpdate` in `cmd/cubit/update.go`, which verifies the download first.
  `updateAvailable` offers only a strictly newer version.
- **Event fields and inputs in the action**: a step's `env:` block.

## Accepted risks

| Risk | Why it is accepted | Holds as long as |
|---|---|---|
| The dashboard that `cubit serve` shows has no login | it is for the person at that computer | it listens only on this computer |

## Judging a finding

1. Does the attacker it needs already hold a trusted position above, without going through a change
   under review? Then it is a correctness bug at most, not a vulnerability.
2. Does untrusted input reach something it can harm, without the handling stated above? Then it is a
   vulnerability.
3. Is its whole harm an accepted risk, under the stated condition? Then it is settled.
4. Is it not covered here? Say so, and judge it on its own.
