# ATQS Public Data

This repository contains **public-safe, aggregated dashboard snapshots** produced by the private ATQS research system.

## Contents

- `data/dashboard/latest.json`: latest dashboard summary (aggregated counts and research status only).
- `.github/workflows/atqs-private-runner.yml`: a small orchestration workflow. It checks out the private ATQS source into a temporary GitHub-hosted runner, executes its governed collection workflow, persists research state only to the private ATQS `atqs-state` branch, and publishes only the public-safe dashboard snapshot here.

## One-time setup

In this repository, open **Settings → Secrets and variables → Actions → New repository secret** and add:

- `ATQS_PRIVATE_REPO_TOKEN`: a fine-grained GitHub token restricted to `yyy666001-afk/ATQS`, with **Contents: Read and write**. It is used only to check out the private source and restore/persist the private `atqs-state` branch. Never put the token in a file or workflow input.

The public repository's own `GITHUB_TOKEN` is used to update only `data/dashboard/latest.json` on this repository. No private research files are uploaded here.

## Safety boundary

This repository may contain the single orchestration workflow described above and the aggregated dashboard snapshot. It must never contain private ATQS source code, raw market archives, normalized security-level research data, credentials, private model memories, paper-account ledgers, personal information, or broker credentials. Live execution is not authorized.

The private ATQS repository remains the source of truth. The public workflow uses standard GitHub-hosted runners for public repositories; the private code and durable state remain private.

## Data and execution limits

- The workflow schedule is 15:30 Taiwan time on weekdays; GitHub may delay scheduled starts.
- A successful workflow run is not assumed until its job steps, collection outputs, state-branch commit, and published dashboard are verified.
- GitHub-hosted runner disks are ephemeral. Durable ATQS state is stored on the private `atqs-state` branch, not on the public repository.
- The workflow collects only sources already enabled by the private ATQS source registry. It does not enable pending-review historical endpoints or automated MIS polling.
