---
name: rule-web-account
description: Apply or assess Web sign-in, wallet, invitations, gifts, scene and attachment consent, purchase errors, recovery and display confirmation.
---

# Web accounts and reading authorization

## Preserve identity across tabs

Keep the account and installation record in origin-scoped IndexedDB. Preserve recovery of an interrupted temporary account creation with its original peer and saved record. Never silently replace an uncertain wallet. Keep private sign-in IDs out of share links and private data out of cross-tab notices. Omit credentials, purchase packets, replies and keys from logs.

Only a completed identity decision can open personal storage. A late wallet update cannot resolve a pending identity.

Use the [account session](../../../src/account/session.ts) to serialize mutations under the account Web Lock. Cancel expired waits, revalidate identity inside the lock and hold it through purchase settlement. Balance refresh and invitation status checks must not resubmit a write. Gift inventory display grants no reward.

## Check consent before dispatch

Require separate consent for scene and attachment charges. Explicit slideshow consent covers only the agreed scene limit for that run. Recheck the account ID and session generation, current source eligibility, reader, verified target and applicable media readiness after balance preflight and immediately before sending. The service determines the actual charge in its receipt.

Before sending, persist the [ledger](../../../src/account/ledger.ts) reservation by account, source, scene identity, scene CID and charge kind. Keep that protection across album editions. Stop if the reservation cannot be recorded. The protocol offers neither a purchase lookup nor an idempotency key.

## Recover according to the evidence

- Proven unsent or definitively refused purchases may release the reservation. A new purchase requires a fresh action.
- If a debit remains possible after a timeout, cancellation or invalid reply, keep the hold and report the unknown outcome. Never replay the purchase or infer its result from a balance.
- Settle a valid receipt under the original account even if the reader closed or the session changed after dispatch. Before returning a reading key, recheck the account ID and session generation. Never pass the key to a replacement session or restore a revoked grant.
- Keep protection continuous from a valid receipt until actual display. Reload content only with the original tab's live in-memory grant for the matching account, target, signed edition and packet. Never charge again to repair a load.
- Confirm only grants that produced [visible content](../../../src/reader/visibility.ts). A poster or successful playback request is insufficient. Retry a failed local confirmation only for those same grants.
