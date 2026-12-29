---
type: architecture
title: "Startup and signed network policy"
description: "Trace a failed startup or disappearing source through site settings, signed policy and the account endpoint."
tags: [startup, IPFS, policy, networking]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-29T07:07:36.168Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-df57e871d8998fe662deb888
    resource: repo://src/app/connection.ts
  - id: openwiki-source-ce6028a2101bb83ca3bc6a92
    resource: repo://src/app/Shell.vue
  - id: openwiki-source-c1e8f4258e64bf41949e997a
    resource: repo://src/catalog/config.ts
  - id: openwiki-source-69805284782c5b610afd43f5
    resource: repo://src/catalog/policy.ts
  - id: openwiki-source-c88da7a85d123f1cebebabfc
    resource: repo://src/network/client.ts
  - id: openwiki-source-40cfe09c0b1437182e1e4a18
    resource: repo://src/network/project-peers.ts
  - id: openwiki-source-04b3d38800783f4ecef3ae3e
    resource: repo://src/network/user-wire.ts
  - id: openwiki-source-a7b1f2bc5adda08f1a96053a
    resource: repo://tests/network/operation-record.test.ts
generated: { by: "smartkit", at: "2026-12-29T07:07:36.168Z" }
---

# Startup and signed network policy

## Three different decisions

| Question | Owner | Failure outcome |
| --- | --- | --- |
| Can this installation start? | [Shell](../../src/app/Shell.vue) and [site configuration](../../src/catalog/config.ts) | The page offers recovery before restoring the library or initializing the account. |
| Which sources may appear? | [Connection state](../../src/app/connection.ts) and [source policy](../../src/catalog/policy.ts) | Production requires verified policy. A fixed list cannot admit a disallowed publisher. |
| Where can an account request go? | [User transport](../../src/network/user-wire.ts) | An absent or unusable Web endpoint can disable sign-in while a valid catalog remains available. |

The site reads fresh same-origin `/config.json`. An explicit `{}` allows editable sources. An empty list, unknown property or HTML fallback cannot activate that mode. When troubleshooting a newly hosted site, check the response type and contents before investigating peer discovery.

## Following an Operation refresh

[The network client](../../src/network/client.ts) resolves the fixed production publisher with IPNS validation. [Project peering](../../src/network/project-peers.ts) gives Pin a short opportunity to help locate blocks. Normal Bitswap discovery remains available. Discovering a peer establishes no policy.

The client compares signed sequence numbers before loading the body. A lower sequence or a different path at the same sequence fails. A higher sequence clears the published endpoint and signals pending policy immediately. An older body arriving late cannot replace it. If the new body fails, the observed head still guards against rollback.

The production observer builds the catalog with country `Unknown`. View and subscription permissions have separate checks. Losing the catalog revokes reading grants, while removing a source revokes its grants selectively. Account and catalog revisions also invalidate the media cache. See [catalog resolution](../workflows/catalog.md) and [account recovery](../workflows/authorization.md).

## Evidence for regressions

[Site configuration cases](../../tests/ui/site-config.test.ts) exercise redirects, invalid settings and stream limits. [Operation tests](../../tests/network/operation-record.test.ts) reorder concurrent responses and fail the newer body. [Validation](../operations/verification.md) distinguishes these checks from a real connection to a production peer.
