# OtakuRoom Web agent entry

## Project rules

Apply SmartKit plugin Rules for shared precedence. Keep project Rule policy in the files listed below.

### Required rules

Before starting a task, ensure the complete applicable content of every Rule below is available. Reuse content already in context while it remains current. Read missing content, including after compaction, and refresh affected content when there is evidence of a change.

- `.agents/rules/constraints.md`
- `.agents/rules/web-constraints.md`

## Web skills

Use native discovery for every affected behavior, including review. Before each decision, load the matching English entries directly if discovery misses them. Report any unavailable required guidance and pause the dependent decision. Chinese mirrors are documentation only.

- [UI](.agents/skills/rule-web-ui/SKILL.md) covers Vue, TypeScript views, navigation, labels and browser state.
- [Resources](.agents/skills/rule-web-resources/SKILL.md) covers retrieval, signed catalogs, protocols, caching and media.
- [Accounts](.agents/skills/rule-web-account/SKILL.md) covers identity, wallet, invitations, gifts, purchase consent, failures, recovery and display confirmation.
- [Verify a change](.agents/skills/verify-web-change/SKILL.md) guides check selection before edits, testing, builds, PR delivery and publication checks.

## Agent skills

### Issue tracker

- Track issues and specifications in OtakuRoom/Web's GitHub Issues. [Issue tracker](docs/agents/issue-tracker.md)

### Triage labels

- Use the five canonical labels when triaging issues. [Triage labels](docs/agents/triage-labels.md)

### Domain docs

- Use the root `GLOSSARY.md` and `docs/adr/` for this repository's single domain context. [Domain docs](docs/agents/domain.md)
