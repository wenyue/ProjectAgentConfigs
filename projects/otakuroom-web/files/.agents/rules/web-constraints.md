# OtakuRoom Web constraints

## Match App behavior within the Web scope

Web is a static, read-only client for published content. For a shared feature, establish the App's observable behavior from current authorized evidence and trace the corresponding Web path through the [maintainer guide](../../docs/architecture.md), implementation and tests. Flag material gaps before relying on an assumption of parity. Public builds must remain independent of private checkouts.

Set the user-visible parity target and acceptable differences first, design architecture and interfaces second, and implement last. Match user intent, outcomes and safety boundaries; adapt browser interaction instead of mechanically copying pixels or native implementation.

Keep the Web experience and implementation no more complex than the App equivalent. Avoid extra interaction steps or abstractions that add no useful behavior. Simplify for browser and maintenance costs where accepted behavior permits. Reuse existing owners and browser capabilities before introducing a layer or service. Preserve explicit Web differences, authorization and recovery guarantees. Omit compatibility layers solely for previous Web users. Current App links, shared protocols and safeguards for outstanding transactions remain live contracts.

Have a non-author independently review material designs before implementation. Establish resource budgets in the design: bound memory and cache lifetime, downloads, CPU and rendering, and concurrency; design cancellation and failure recovery within those limits. Necessary unit and integration tests are evidence of behavior, not the definition of parity.

Record each settled divergence and its reason in the single public parity document, `docs/app-parity.md`, and at the nearest relevant Web code boundary. If no corresponding feature exists, use the adjacent existing capability entry rather than creating a stub. Public rules, documentation, code comments, PRs and test material describe observable App behavior and approved public contracts, not private App implementation. Keep private evidence separate; do not disclose the App's private files, source code, classes or functions, internal architecture, protocols, algorithms, data structures, internal revisions or links.

## Trace a Web contract from input to result

When changing or assessing a Web interface, stored value or lifecycle, follow the user action or external input through the registered runtime path to the observable result. Include unchanged callers across affected domains. Check accepted domain decisions and public contracts against the implementation and tests. Resolve material discrepancies before relying on either. A type or fixture alone cannot show that a feature is enabled.

Identify which inputs the caller can trust, when the operation is allowed and how the caller knows it finished. Distinguish deployment limits, facts established by a signed publication, the current selection and work already in flight. Share a decision only where its authority, effects and lifetime hold for each caller. Leave presentation choices with the consuming view.

Validate browser, stored and wire values at runtime before treating them as typed data in TypeScript. Use project terms and distinguish states that require different caller actions. Make each limit's scope and unit clear, such as bytes per read or milliseconds waiting for a lock. Preserve framework signatures and public field names unless their contracts change. Trace generated types and shipped assets to their sources and verify the actual consumers after a change.

These Web requirements supplement `smartkit:rule-code` for code, `smartkit:rule-code-comment` for comments and `smartkit:rule-error-handling` for operation outcomes. Before deciding or reviewing error behavior, apply the complete error handling entry and every reference it requires. Several may apply together, as when a purchase is cancelled after a reservation was saved. Report missing required guidance and pause the affected decision.

## Keep work and authority scoped

Group related fixes in the authorized task checkout. Do not create a worktree per bug. Check the intended base before reusing a checkout. Isolate distinct work only within the agreed worktree and branch scope.

For maintenance of official `OtakuRoom/Web` source, verify the project owner's existing standing source-merge authorization independently of this public document. Under that authorization, agents may merge an in-scope source PR into `main` without asking the user for individual approval once independent non-implementers have passed both specification and standards review and technical quality review, required verification and CI have passed, the exact official head, base and resulting tree are confirmed, and no blockers remain.

Honor narrower instructions, including review-only or local-only work. This public document does not establish that authorization. The verified standing grant covers only that merge. It leaves the existing authorized Web publication workflow intact and grants no further production access, secret use, real charges or authority over forks, configuration repositories or other projects.
