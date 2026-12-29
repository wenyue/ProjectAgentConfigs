---
type: architecture
title: "Private media and playback"
description: "Follow a paid scene from format checks and native decoding to a video range request in the owning browser tab."
tags: [media, video, service-worker, attachments]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-29T07:07:36.168Z
sources:
  - id: openwiki-source-916d50bf10a653537d0a9c6e
    resource: repo://public/media-worker.js
  - id: openwiki-source-f893a5a892d548891a097cb5
    resource: repo://src/media/native-scene.ts
  - id: openwiki-source-8be9eb06e6e32baad24b14de
    resource: repo://src/media/video-bridge.ts
  - id: openwiki-source-8ac5c78fd6f98088e353617a
    resource: repo://src/reader/access.ts
  - id: openwiki-source-2a75983faf52675807510303
    resource: repo://tests/media/reader-video.spec.ts
  - id: openwiki-source-c6d69191713c9059752e8335
    resource: repo://tests/network/video-stream.spec.ts
generated: { by: "smartkit", at: "2026-12-29T07:07:36.168Z" }
---

# Private media and playback

## Before the first frame

[The native reader](../../src/media/native-scene.ts) checks the current access context and loads the production codec before asking for a scene key. A video scene also probes the playback channel at this point. The scene key unlocks the descriptor that identifies pictures, text or attached files. Size-bounded IPFS reads can retry a transient failure. The call requesting the key sits outside that retry.

The descriptor may reveal another charge. The reader checks the individual formats and reports candidates before requesting an attachment key. An unsupported file can coexist with another usable file. With no candidate, the reader surfaces the probe failure or unsupported format before requesting attachment access. A supported container still gives no guarantee that the browser can decode its private stream. See [purchase recovery](../workflows/authorization.md) for the distinction between a receipt and display.

## What a private video URL means

1. [The page bridge](../../src/media/video-bridge.ts) checks playback support and rejects a different worker controlling the site. It registers a random token with a handler in the current document. The video element gets a same-origin `/_media/` URL.
2. [The worker](../../public/media-worker.js) intercepts this namespace. It checks the destination, method, token and requesting window, then passes the range to that window through a message channel. Another tab lacks the matching handler. Failure ends the request inside the worker without a network fallback.
3. The page parses the range and supplies a private, non-cacheable response. The worker requests one chunk per pull and checks each chunk against the remaining length and a 256 KiB ceiling. The bridge transfers a copy so cached neighboring bytes remain in the page.
4. [Reader access](../../src/reader/access.ts) checks identity on range reads and can wait for pending policy. A page hide, reader abort or worker replacement ends the handler's lifetime. A copied URL cannot restore it.

## Distinguish failure modes

[Reader video cases](../../tests/media/reader-video.spec.ts) separate playback consent, reload after a failed authorized read and missing first-frame evidence. [The network test](../../tests/network/video-stream.spec.ts) covers seeking and tab isolation with local peers. See [navigation](../workflows/navigation.md) for paused restoration and [validation](../operations/verification.md) for production codec coverage.
