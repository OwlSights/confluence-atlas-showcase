# Confluence Atlas

Confluence Atlas helps researchers test a claim by asking what must be true for it to hold. A workspace brings the question, its dependencies, and the evidence for or against it into one place.

## Implemented in the reviewed source

- Each research workspace has its own dependency map, evidence, and reports.
- A researcher can submit a draft with source references for review. The draft and its review status remain distinguishable from accepted evidence.
- A report can retain earlier versions so a reader can follow revisions.

## Tested in development

A November 2026 development review examined how to record a required condition for a specific target. Its archived logs report 267 passing backend tests and 77 passing frontend tests. Those totals cover the broader suites. The review package describes this work as unmerged at the time of testing.

## Synthetic example

Could a fictional library open a reading room on Monday? The furniture delivery receipt supports one part of the plan. The room also requires an occupancy inspection, and the fictional inspection calendar lists Tuesday as the earliest appointment. Even with the furniture in place, the available evidence does not support a Monday opening. A signed inspection record dated Friday would give the researcher a reason to revisit that conclusion.

## Proposed next milestones

1. Walk through the reading-room example from initial question to revised conclusion using synthetic records.
2. Verify that changing the inspection evidence updates the assessment for the reading room and leaves an unrelated project alone.
3. Publish the observed results alongside the example so readers can compare the expected and actual behavior.

## Development notes

- [December 25, 2026: observed synthetic condition replay](development-notes/2026-12-25-synthetic-condition-replay.md). The project assessment changed from on track to at risk and back to on track as reviewed fictional supply evidence changed. Hosted pilot preparation is underway; no public deployment is claimed.
- [December 27, 2026: Navigator and hosted pilot checkpoint](development-notes/2026-12-27-hosted-pilot-checkpoint.md). R7 has been installed and checked on a dedicated private test host; synthetic recovery and basic responsiveness passed. External access and first-five pilot invitations remain gated on security and recovery verification.
