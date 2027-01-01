---
name: rule-web-resources
description: Apply or assess Web resource fetching, signed catalogs, IPFS, protocol schemas and transports, caching, media and rendered publication content.
---

# Web resources and trust

## Verify authority separately from availability

Use the browser's authenticated WSS or WebTransport connections and verified IPFS reads. Pin is an optional peer for block discovery. Preserve normal Bitswap discovery, IPNS validation and CID checks. Do not introduce a public gateway or content proxy. Account connections require the signed Web peer and addresses from the fixed Operation publisher. If missing or invalid, leave accounts unavailable. Never fall back to a native endpoint, HTTP or guest identity.

Use the current verified [Operation](../../../src/network/client.ts) for production policy. A newer signed head immediately suspends the old policy until the new body verifies. Reject lower sequences and conflicting equal sequences in the running client. A failed refresh cannot restore old authority. A stale success cannot replace newer policy, and a stale failure cannot revoke it.

Deployment configuration can only narrow the [permitted catalog](../../../src/catalog/policy.ts). Respect distinct view and add restrictions. Without an approved country provider use the App's `Unknown` behavior. Recheck links, saved rows and caches against current access and the signed publication identity. A CID alone cannot choose an edition. A verified offline listing can support browsing but cannot authorize reading.

Before applying a deferred result governed by policy or reusing it as authorized content, check that its policy generation is still current, even if the CID and permitted sources are unchanged. Verified bytes establish integrity. Permission to use them depends on the signed path, edition and requested action.

## Bound reads and rendering

Limit bytes, concurrency and lifetimes. [Retry a failed read](../../../src/network/read-retry.ts) at most once for a recognized transient transport error while online and active. Keep integrity failures and mutations out of this path. Reuse partial results only while their signed path and permissions remain valid.

Keep private media in bounded tab memory. Bind same-origin video range requests to the owning tab and live grant. Release stale buffers and handles on invalidation. [Sanitize reading text](../../../src/reader/text.ts) before insertion, deny remote embeds and keep third-party executable scripts out of the page.

## Change protocols at their source

Follow the [snapshot and generation contract](../../../src/content/schema/README.md) and [UserServer field projection](../../../src/content/schema/user-protocol.md). Verify the approved upstream revision and public scope before synchronization. Regenerate static codecs through their owners. Keep test publishers and fixtures isolated from production.
