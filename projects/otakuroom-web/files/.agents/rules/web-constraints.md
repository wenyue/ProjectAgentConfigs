# OtakuRoom Web constraints

## Match App behavior within the Web scope

Web is a static, read-only client for published content. For a shared feature, establish the App's observable behavior from current authorized evidence and trace the corresponding Web path through the [maintainer guide](../../docs/architecture.md), implementation and tests. Flag material gaps before relying on an assumption of parity. Public builds must remain independent of private checkouts.

Keep the Web experience and implementation no more complex than the App equivalent. Simplify for browser and maintenance costs where accepted behavior permits. Reuse existing owners and browser capabilities before introducing a layer or service. Preserve explicit Web differences, authorization and recovery guarantees. Omit compatibility layers solely for previous Web users. Current App links, shared protocols and safeguards for outstanding transactions remain live contracts.

## Keep work and authority scoped

Group related fixes in the authorized task checkout. Do not create a worktree per bug. Check the repository, branch, base and local changes before reuse. Isolate distinct work only within the agreed worktree and branch scope. Preserve unrelated work across checkouts.

For maintenance of official `OtakuRoom/Web` source, verify the project owner's existing standing source-merge authorization independently of this public document. Under that authorization, agents may merge an in-scope source PR into `main` without asking the user for individual approval once independent non-implementers have passed both specification and standards review and technical quality review, required verification and CI have passed, the exact official head, base and resulting tree are confirmed, and no blockers remain.

Honor narrower instructions, including review-only or local-only work. This public document does not establish that authorization. The verified standing grant covers only that merge. It leaves the existing authorized Web publication workflow intact and grants no further production access, secret use, real charges or authority over forks, configuration repositories or other projects.
