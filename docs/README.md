# Glimmer — documentation map

Glimmer / روزنه is a Persian-first private-first journaling product for noticing what is worth seeing and observing the ebb and flow of feelings. The documents below are living contracts, not claims about unvalidated outcomes.

| Document | Answers | Owner |
| --- | --- | --- |
| ../PRODUCT.md | History and decisions of the private prototype | Product |
| PRD.md | Why we build, user jobs, scope, success signals | Product |
| UX.md | Journey, interaction rules, states, user language | Design |
| ../DESIGN-SYSTEM.md | Visual foundations, components, behavior and accessibility | Design |
| DOMAIN.md | Entity vocabulary, invariants, compatibility | Engineering |
| ARCHITECTURE.md | Current architecture, trust boundaries, future migration | Engineering |
| PRIVACY-SECURITY.md | Data handling, threats, safeguards and launch bar | Product + Engineering |
| QUALITY.md | Acceptance tests, test levels and release gates | Design + Engineering |
| ROADMAP.md | Next experiments, milestones and go/no-go decisions | Product |
| DECISIONS.md | Decision record and trade-offs | Team |

Read the source and relevant decision records before changing behavior. Product rationale lives in PRD/UX/decisions; implementation and documented acceptance criteria should agree. UI specimens are regenerated with `node build-design-system.cjs`; run `node test.cjs` before release. A successful build isn't evidence of product adoption or security certification.
