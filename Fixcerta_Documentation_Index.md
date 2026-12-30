[Fixcerta](README.md) / Documentation index

# Fixcerta design library

**Version 1.1, 4 October 2026**
Read the [complete design in your browser](Fixcerta_Product_Documentation_v1_1.pdf) or use the individual Word documents below. This is a planning and research package. Implementation, security certification and production readiness remain unverified.

## Choose a starting point

- **Reviewing a patch?** Try the [six invoice decisions](docs/invoice-review.md), then inspect the [approval path](docs/assets/review.png).
- **Evaluating the architecture?** Follow the [trust boundaries](docs/assets/architecture.png) and the [evidence record](docs/assets/evidence.png).
- **Assessing feasibility?** Read the quality and economics model alongside the decision register. Cost assumptions and proposed targets still need measurement.

## Product and requirements

| Original document | What it answers |
| --- | --- |
| [00 · Suite guide and reading map](Fixcerta_00_Guide.docx) | What does the proposal cover, and which decisions remain open? |
| [01 · Business requirements](Fixcerta_01_BRD.docx) | Who owns the problem and how would a team judge value? |
| [02 · Product requirements](Fixcerta_02_PRD.docx) | What should reviewers see at assessment, proposal, verification and deployment? |

## Engineering and assurance

| Original document | What it answers |
| --- | --- |
| [03 · Technical requirements](Fixcerta_03_TRD.docx) | How do worker authority, recovery, model routing and evidence retention interact? |
| [04 · Product and system design](Fixcerta_04_Design.docx) | Which components make decisions, run isolated work and preserve records? |
| [05 · Behavior contracts and verified remediation](Fixcerta_05_Behavior_Verification.docx) | When must a product owner intervene, and which checks must remain independent? |
| [06 · Security, privacy and multi-tenancy](Fixcerta_06_Security_Privacy_Tenancy.docx) | How should tenant boundaries, permissions, retention and revocation work? |
| [07 · Integrations and engineering workflows](Fixcerta_07_Integrations_Workflows.docx) | What happens if an event is delivered twice or an external write has an unknown outcome? |

## Research and decisions

| Original document | What it answers |
| --- | --- |
| [08 · Market and competitor research](Fixcerta_08_Market_Competitors.docx) | Which workflows and alternatives informed the proposal? |
| [09 · Feasibility, economics and quality](Fixcerta_09_Feasibility_Economics_Quality.docx) | Which costs, false positives, failed attempts and review effort should a pilot measure? |
| [10 · Decisions, risks and requirements traceability](Fixcerta_10_Decisions_Risks_Traceability.docx) | What evidence would resolve the 25 decision areas and inform the 19 recorded risks? |

The [research workbook](Fixcerta_Security_SaaS_Competitor_Research_2026-09-24.xlsx) and [source register](Fixcerta_Source_Register.csv) preserve the original research context. Consult the dates and qualifications before relying on a comparison. The [branding update report](FIXCERTA_BRANDING_UPDATE_REPORT.md) records the naming changes.
