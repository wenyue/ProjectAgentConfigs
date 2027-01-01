---
name: verify-web-change
description: Plan Web checks before edits, verify Agent guidance or code changes, or assess CI, source PR delivery and Pages publication evidence.
---

# Verify a Web change

## Select checks before editing

Record the checkout, baseline, existing changes and authorized effects. Trace affected behavior to its callers and tests. For a requested assessment, stay within its scope. Use the [verification matrix](../../../docs/architecture.md#verification) for coverage and [Web validation](../../../.github/workflows/app-ci.yml) for exact setup and order.

For project guidance, keep the proposed files, their loading paths and the installed configuration distinct.

1. Identify the configuration owner, authoritative source revision and target checkout. Compare each complete candidate with its pre-edit baseline by exact path, operation and content, including mirrors, supporting files and removed paths. Check scope, links and anchors in the final layout. Compare English and Chinese structure, requirements, exceptions and force.
2. From the supported Web entry, verify required English loads, native discovery and the documented fallback for affected tasks, including cross-domain reviews. Confirm that missing required guidance stops dependent decisions and mirrors remain documentation. Check applicable configuration sync read-only against the owner and revision. Record actual loading and sync evidence separately from static source checks.
3. For Rule or Skill changes, verify that the owner's checks passed and three independent reviewers who did not author the candidate each returned a pass, one for quality, one for fidelity to the intended change and one for correctness. Bind each pass to the same complete candidate fingerprint. After any revision, renew the checks and all three judgments for that candidate. Report missing evidence as a gap.

- For code, run type checks and affected tests. Exercise the visible result and relevant failure or cancellation path.
- Use the browser suite for the built preview, media fixtures for reader and billing interactions, network fixtures for transport and tab isolation, and native publication fixtures for signed content. Keep accounts, peers and issuers synthetic and local. Isolated tests cannot establish live billing or device support.
- For build or release changes, use CI's Node version and pinned package manager. Verify the renderer archive before the frozen install. Preserve [release pins and version synchronization](../../../README.md#development). Run protocol checks and test the ordinary build before the [production codec build](../../../native-scene-codec/README.md) replaces `dist`. Test the native artifact and Pages preparation, including integrity, headers and routing.

Report exercised cases, results and gaps. A missing prerequisite, failed check or skipped required suite leaves the corresponding verification incomplete.

## Verify the actual PR before merging

1. Match the authorized scope to the entire official PR diff. Record repository, PR, source and target refs, exact head and base commits and the proposed merge tree. Check what revision and tree each CI run exercised.
2. Obtain independent reviews from reviewers uninvolved in implementation. Supply the accepted request, applicable standards, comparison and verification evidence. Require explicit conclusions on specification and standards compliance and on technical quality, covering the whole candidate.
3. Confirm all required checks and CI passed and no blockers remain. Immediately before an authorized merge, recheck the official refs and result tree against that evidence. If anything changed, stop, recompute the comparison and renew affected checks and reviews. If identity or authorization cannot be confirmed, hand off the gap. After merging, verify the resulting commit and tree on the target.

## Distinguish merge from publication

PR validation does not publish. The existing workflow can publish a validated push to official `main` through `web-production`. Preserve the same tested native artifact and its separate manifest tied to that commit. A superseded run can succeed without publishing. Report deployment only with evidence matching the actual Pages deployment to the intended revision. Leave an uncertain result open for inspection before any authorized retry.
