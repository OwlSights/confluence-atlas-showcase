# Confluence Atlas

Confluence Atlas helps researchers test a claim by asking what must be true for it to hold. A workspace brings the question, its dependencies, and the evidence for or against it into one place.

## Current status — January 1, 2027

Atlas is now a working, invitation-only hosted prototype. The founder has successfully accessed it on a computer, phone and tablet. The responsive interface emphasizes one primary action, clear evidence status and expandable details. The First Five pilot is the next milestone, not a public launch.

**Try it across domains:** examine a career decision, a supplier dependency, real estate assumptions, a technology project or an investment thesis. Atlas helps organize questions, dependencies and supporting or opposing evidence; it does not tell you what to buy or predict stock prices.

**Current boundaries:** broad automated internet retrieval and private newsletter integration are not enabled. Permitted public excerpts and citation references can be entered for human review. Approved online-source retrieval is being validated separately.

This public repository is a development showcase, not the production source code.

## Implemented in the reviewed source

- Each research workspace has its own dependency map, evidence, and reports.
- A researcher can submit a draft with source references for review. The draft and its review status remain distinguishable from accepted evidence.
- A report can retain earlier versions so a reader can follow revisions.

## Tested in development

A November 2026 development review examined how to record a required condition for a specific target. Its archived logs report 267 passing backend tests and 77 passing frontend tests. Those totals cover the broader suites. The review package describes this work as unmerged at the time of testing.

## Synthetic example

Could a fictional library open a reading room on Monday? The furniture delivery receipt supports one part of the plan. The room also requires an occupancy inspection, and the fictional inspection calendar lists Tuesday as the earliest appointment. Even with the furniture in place, the available evidence does not support a Monday opening. A signed inspection record dated Friday would give the researcher a reason to revisit that conclusion.

## Next milestones

1. Complete the final mobile layout review.
2. Invite the First Five testers individually and gather feedback using a 15-minute guided exercise.
3. Evaluate what helps users make better-supported decisions, then prioritize improvements and validate approved online-source retrieval before enabling it more broadly.

## Development notes

- [December 25, 2026: observed synthetic condition replay](development-notes/2026-12-25-synthetic-condition-replay.md). The project assessment changed from on track to at risk and back to on track as reviewed fictional supply evidence changed. Hosted pilot preparation is underway; no public deployment is claimed.
- [December 27, 2026: Navigator and hosted pilot checkpoint](development-notes/2026-12-27-hosted-pilot-checkpoint.md). R7 has been installed and checked on a dedicated private test host; synthetic recovery and basic responsiveness passed. External access and first-five pilot invitations remain gated on security and recovery verification.

- [January 1, 2027: First Five private pilot checkpoint](development-notes/2027-01-01-first-five-private-pilot.md). Hosted prototype and founder cross-device access verified; external pilot and broader retrieval remain gated.
