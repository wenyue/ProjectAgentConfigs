---
type: workflow
title: "From a source to a signed album"
description: "Trace directory retries, partial galleries, publisher selection and watchlist edition changes."
tags: [catalog, gallery, watchlist]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-29T07:07:36.168Z
sources:
  - id: openwiki-source-d8f361f2873989132e76a084
    resource: repo://src/app/runtime.ts
  - id: openwiki-source-5e239758bdca3a25d56d145b
    resource: repo://src/catalog/publications.ts
  - id: openwiki-source-b399eef79bf8bf890c65d09a
    resource: repo://src/records/storage.ts
  - id: openwiki-source-eb06f6530e7bd59096a35428
    resource: repo://src/workshop/directory.ts
  - id: openwiki-source-6919bfab96a8d139669dd78e
    resource: repo://src/workshop/query.ts
  - id: openwiki-source-5d0e73c0518379e9f8d54083
    resource: repo://tests/media/gallery-editions.spec.ts
generated: { by: "smartkit", at: "2026-12-29T07:07:36.168Z" }
---

# From a source to a signed album

## Why can one source fail while others remain visible?

The [directory](../../src/workshop/directory.ts) refreshes allowed membership under the current [network policy](../architecture/trust.md). Up to four workers process source rows. A retry can join an active attempt and keep healthy rows. A timeout can leave independently verified results visible. A failed ownership or signature check clears the affected provisional data.

The [publication reader](../../src/catalog/publications.ts) resolves the source name again before reusing a prior object. Reuse requires the same signed path and an object known to the reader. The [runtime](../../src/app/runtime.ts) associates verified manifest pages with a partial view and catalog revision. A transient gap can produce a partial gallery when other pages succeeded. A permanent read failure invalidates that publication.

## Which album does a link open?

An album link without a publisher can search allowed sources and skip an unavailable candidate during initial discovery. After a publisher matches, its scene directory owns the result. A failed directory read surfaces as an error. It cannot silently switch the user to another publisher. [Scene navigation](navigation.md) follows the selected album.

## Why is a watchlist update missing?

[Search](../../src/workshop/query.ts) checks the preset and active filters separately. Each layer keeps its own group of alternative tags, and custom tags include the source name. A filtered list can hide ambiguity in the underlying publication. For example, two records for one CID with different identities mark both identities as conflicting. A partial refresh of the same signed path retains known conflicts.

The [edition tests](../../tests/media/gallery-editions.spec.ts) cover hidden duplicates and incomplete catalogs suppressing update offers. At confirmation, [watchlist storage](../../src/records/storage.ts) rereads committed rows, checks the expected old entry and requires a newer version of the same album. It replaces the entry in place. Web Locks serialize this operation where available. The fallback performs the checks without that cross-tab lock.
