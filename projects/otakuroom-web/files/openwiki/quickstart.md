---
type: quickstart
title: "OtakuRoom Web quickstart"
description: "Find the owner of startup, catalog, authorization, playback, history and delivery behavior in the Vue client."
tags: [OtakuRoom, Web, quickstart]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-29T07:07:36.168Z
sources:
  - id: openwiki-source-115b2dad781e2a2c5b5a980d
    resource: repo://docs/architecture.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-4d2f7ccabb908252b9c38a46
    resource: repo://src/app/routes.ts
  - id: openwiki-source-ce6028a2101bb83ca3bc6a92
    resource: repo://src/app/Shell.vue
  - id: openwiki-source-c1e8f4258e64bf41949e997a
    resource: repo://src/catalog/config.ts
  - id: openwiki-source-d4189bbeecb62806cb297b5a
    resource: repo://src/main.ts
generated: { by: "smartkit", at: "2026-12-29T07:07:36.168Z" }
---

# OtakuRoom Web quickstart

## Start with the browser

OtakuRoom Web is a read-only Vue 3 and TypeScript client. The [maintainer guide](../docs/architecture.md) maps user actions to their owners. A static site serves the client and public configuration. The browser reaches authenticated peers directly.

[The Vue entry point](../src/main.ts) waits for the initial route before mounting the shell. If routing fails, the original document keeps its reload action. [Shell](../src/app/Shell.vue) then loads [site settings](../src/catalog/config.ts) from `/config.json`. Failure stops startup before library restoration or account initialization. A successful load establishes the site configuration, restores local records and starts policy and account checks.

## Find a symptom

| Question | Follow this path |
| --- | --- |
| Why does startup fail or a source disappear? | [Site configuration, signed Operation and network policy](architecture/trust.md) |
| Why is a gallery incomplete or an edition update missing? | [Source discovery, filtering and watchlist updates](workflows/catalog.md) |
| Can an interrupted account or purchase be retried? | [Account recovery, debit holds and receipts](workflows/authorization.md) |
| Why does an authorized attachment fail to play? | [Native decoding, private ranges and tab ownership](architecture/media.md) |
| Why did Back restore a different page? | [Scene changes, visibility and visit tokens](workflows/navigation.md) |
| Which test exercises this behavior and which build ships? | [Validation and Pages delivery](operations/verification.md) |

## Follow a link without spending

In the [route table](../src/app/routes.ts), `/album/view/:cid` and its scene path use the same publication page. A scene query selects a card. A scene path enters the reader. Opening either address does not buy content. The [reading guide](../README.md) explains separate scene and attachment consent.

For local checks, the [package scripts](../package.json) provide `corepack pnpm build` for public preview and `corepack pnpm test:browser` for its browser tests. Production includes the native decoder and can create a real account. The isolated media suite exercises paid flows with synthetic accounts.
