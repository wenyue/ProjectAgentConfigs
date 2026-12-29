---
type: workflow
title: "Scene navigation and reading position"
description: "Follow a scene switch through visible-frame checks, tab-local exit samples and cross-tab history invalidation."
tags: [reader, navigation, history, viewport]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-29T07:07:36.168Z
sources:
  - id: openwiki-source-115b2dad781e2a2c5b5a980d
    resource: repo://docs/architecture.md
  - id: openwiki-source-1dd7131d4fe64281844bb2fd
    resource: repo://src/app/navigation.ts
  - id: openwiki-source-4d2f7ccabb908252b9c38a46
    resource: repo://src/app/routes.ts
  - id: openwiki-source-34a4dae6f9cc7a4daab0ed26
    resource: repo://src/reader/ReaderPage.vue
  - id: openwiki-source-4b4b0c4ebf958f049ba7f2ec
    resource: repo://src/reader/ReaderStage.vue
  - id: openwiki-source-9cec1a930835ab3264e18492
    resource: repo://src/reader/session.ts
  - id: openwiki-source-abcca82655575fb7b67afa4e
    resource: repo://src/reader/VideoPlayer.vue
  - id: openwiki-source-b399eef79bf8bf890c65d09a
    resource: repo://src/records/storage.ts
  - id: openwiki-source-2084e5cfcd3afdb667a49ba7
    resource: repo://tests/media/account-reader-ui.spec.ts
generated: { by: "smartkit", at: "2026-12-29T07:07:36.168Z" }
---

# Scene navigation and reading position

## What does Back restore?

Workshop and Settings park separate visits in [tab navigation](../../src/app/navigation.ts). Browser Back follows history order. The in-page Back button follows a logical parent, which may occupy a different history position. The shared reset marker lets a returning document discard stale filters after an account change. Review and resume guards survive that reset.

A [scene route](../../src/app/routes.ts) identifies an album CID and scene identity. Reopening it still requires the [current edition](catalog.md) and [account authorization](authorization.md). A stored location alone cannot resume automatic playback. The [video player](../../src/reader/VideoPlayer.vue) restores rate and a bounded time after metadata arrives.

## When does reading progress advance?

The [reader session](../../src/reader/session.ts) accepts a visible, successful action in the current scene. In video scenes a still image cannot establish delivery. The first eligible frame can open a progress record and confirm delivery. A later viewport callback can update that visit only. Reviewing historical scenes still confirms delivery while leaving ordinary progress alone.

## Switching scenes before a write finishes

Consider a reader who sees page two, opens the next scene and immediately returns. The normal observer or history write may still be waiting. [ReaderPage](../../src/reader/ReaderPage.vue) requests a snapshot before switching scenes manually or by slideshow. [ReaderStage](../../src/reader/ReaderStage.vue) samples the selected frame even if its observer has yet to install a checkpoint. The session still checks visibility. The [browser regression test](../../tests/media/account-reader-ui.spec.ts) expects page two on return and one purchase throughout.

[Storage](../../src/records/storage.ts) keeps one durable scene per album and up to 24 earlier positions in memory. The tab's exit hint applies only to a matching visit token after edition and binding checks. Another tab's deletion invalidates outstanding work for that visit. Undo gets a fresh token. Restoring a position never recreates the [media stream](../architecture/media.md).
