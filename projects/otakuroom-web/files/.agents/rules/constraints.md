# Constraints

## Preparation and checkpoints

- On the first use of a newly created linked worktree, when a required environment prerequisite is shown missing or stale, or when preparation is explicitly requested, use [prepare-worktree-environment](../skills/prepare-worktree-environment/SKILL.md) and require its environment-ready result for that exact root before dependent work. Another checkout's readiness cannot substitute.
- Before the first implementation edit, use [change-set-verification](../skills/change-set-verification/SKILL.md) to establish the comparison baseline. Reuse the established baseline for the same checkpoint while it remains valid. For a coherent completed implementation checkpoint, use the same Skill with an independent verifier and resolve required effect or evidence gaps before relying on the result. A passed checkpoint does not establish permission to merge or publish and does not replace delivery-specific reviews or official CI.
