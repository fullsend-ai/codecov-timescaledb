# Upstream divergence tracking

This file tracks modifications to files originating from
[`timescale/timescaledb-docker`](https://github.com/timescale/timescaledb-docker)
that must be maintained during upstream syncs.

The Red Hat image is built from `Containerfile` on the mirror's `internal`
branch in Konflux. That file is an addition upstream has no use for, so it is
not tracked here.

## CI: do not run upstream Docker release builds on pull requests or a schedule

**Files:**
- `.github/workflows/docker-image.yml`
- `.github/workflows/docker-nightly-build.yml`

**Reason:** The workflows target Timescale's RunsOn fleet
(`runs-on/fleet=...`) and push to Docker Hub with upstream secrets. The
fullsend-ai fork has neither, so the jobs stay queued or fail. The Red Hat
TimescaleDB image is built from the `Containerfile` on the mirror's `internal`
branch in Konflux, not from these upstream workflows.

**Upstream status:** local to this fork
**Rebase notes:** When syncing upstream, remove the `pull_request` trigger from
`docker-image.yml`, and the `pull_request` and `schedule` triggers from
`docker-nightly-build.yml`. Keep `workflow_dispatch`, `workflow_call` and the
release-branch push triggers so the upstream workflows remain available for
manual use.
