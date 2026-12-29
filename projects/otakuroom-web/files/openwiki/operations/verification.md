---
type: operations
title: "Validation and Pages delivery"
description: "Choose isolated checks and trace the tested production build into the Pages deployment job."
tags: [testing, CI, deployment]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-29T07:07:36.168Z
sources:
  - id: openwiki-source-998f7548784ff40d3292f333
    resource: repo://.github/workflows/app-ci.yml
  - id: openwiki-source-115b2dad781e2a2c5b5a980d
    resource: repo://docs/architecture.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-6a65d05be0faf56fee847482
    resource: repo://scripts/prepare-pages.mjs
  - id: openwiki-source-a683de5b5c987b14307bc97f
    resource: repo://src/content/schema/README.md
generated: { by: "smartkit", at: "2026-12-29T07:07:36.168Z" }
---

# Validation and Pages delivery

## Which check reproduces the failure?

[Web CI](../../.github/workflows/app-ci.yml) uses Node 24. It checks the canvas renderer release URL in the lockfile and verifies the archive digest before installing with a frozen lockfile and scripts disabled. The [package scripts](../../package.json) separate the ordinary preview from production reading. Order matters because the production codec build replaces `dist`.

| Symptom | Check and boundary |
| --- | --- |
| Incorrect state or protocol output | `corepack pnpm typecheck`, `corepack pnpm test` and `corepack pnpm test:proto-sync`. The ordinary build also checks [generated schema output](../../src/content/schema/README.md) for byte equality. |
| Shell fails on startup | `corepack pnpm build` followed by `corepack pnpm test:browser` exercises the preview. |
| Reader, billing or layout failure | Playwright with [media fixtures](../../tests/media/playwright.config.ts) exercises Vue with synthetic accounts. FFmpeg builds fixtures and layered rendering needs WebGL. |
| Peer or publication failure | [Network tests](../../tests/network/playwright.config.ts) use local Kubo peers. [Native publication tests](../../tests/native/README.md) cover discovery and incomplete manifests. |
| Missing reader or source assets | `build:native-production` and `test:native-production` exercise the [production codec](../../native-scene-codec/README.md) and service worker. |

The [test matrix](../../docs/architecture.md) limits these results to isolated fixtures. A passing test cannot establish live billing or real service availability. See [network policy](../architecture/trust.md) and [media playback](../architecture/media.md) for runtime checks.

## What reaches Pages?

[Artifact preparation](../../scripts/prepare-pages.mjs) inventories the tested files, adds headers and error pages, checks the original assets again and writes a commit-bound manifest outside `dist`. Verification rejects an unexpected commit or file inventory.

Only a push to the canonical repository's `main` enters the upload and publish path. The publish job downloads that commit's artifact and verifies it before deployment. It compares the target with remote `main` before and after the project preflight. Either comparison can end the job successfully without deploying a superseded build.
