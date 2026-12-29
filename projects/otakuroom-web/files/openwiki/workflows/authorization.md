---
type: workflow
title: "Accounts and purchase recovery"
description: "Follow a temporary account retry, a debit with a lost reply and a paid page that failed to display."
tags: [account, authorization, recovery]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-29T07:07:36.168Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-1e2687b3719c0c46084cbc19
    resource: repo://src/account/ledger.ts
  - id: openwiki-source-1b697ccf8c52ffd349942df6
    resource: repo://src/account/session.ts
  - id: openwiki-source-8ac5c78fd6f98088e353617a
    resource: repo://src/reader/access.ts
  - id: openwiki-source-239460382463fa65e9f078b3
    resource: repo://tests/ui/ledger-recovery.test.ts
generated: { by: "smartkit", at: "2026-12-29T07:07:36.168Z" }
---

# Accounts and purchase recovery

## Can the browser recover a temporary account?

The [account session](../../src/account/session.ts) saves the authenticated peer identity before creating a temporary account. If the reply is lost, the installation ID alone cannot identify that wallet. Recovery checks the saved peer first. A missing adapter or a different peer leaves creation uncertain. A first attempt can return to the new state when the failure proves sign-in never started.

## Where can a debit stop?

[Reader access](../../src/reader/access.ts) checks the active account, [source policy](../architecture/trust.md) and verified scene target. It binds authorization to the catalog edition. Discovering an attachment inside a scene leaves a separate decision for the reader.

Within the exclusive account operation, the session checks for a matching grant or a blocking record, verifies the wallet and records a reservation before dispatch. The [ledger](../../src/account/ledger.ts) keys that hold by user, source, scene identity, scene hash and purchase kind across editions. Reusing an in-memory grant also requires the same edition and packet.

| Outcome | Consequence |
| --- | --- |
| Dispatch blocked or a recognized refusal arrives | The session attempts to release its reservation. Failed cleanup keeps the hold. |
| Timeout or malformed receipt | A debit may have happened. The hold blocks another attempt, even from a different album with the same target. Checking the balance cannot settle it. |
| Valid receipt after navigation | The session records the outcome and updates the wallet before checking whether the requesting reader can still use the key. |

## What if the page stays blank?

On receipt, the ledger writes an undisplayed marker before releasing the reservation. If that write fails the reservation still protects the purchase. [First-frame evidence](navigation.md) can acknowledge only the grants held at that instant. A late retry cannot acknowledge a replacement grant.

The [recovery guide](../../README.md) distinguishes **Reload content**, which can reuse a key for [media delivery](../architecture/media.md) in the original tab, from **Retry saving**, which retries local display confirmation. Refreshing loses the key. [Ledger tests](../../tests/ui/ledger-recovery.test.ts) cover lost attachment replies, changed editions and sign-out during dispatch.
