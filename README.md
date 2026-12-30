![Fixcerta — Behavior contracts for security fixes](docs/assets/fixcerta.png)

**A security patch stops one company from reading another company's invoices. It also locks managers out of their own team's invoices. Would you merge it?**

Fixcerta is a proposed AI-assisted application security platform. It would help reviewers check that a patch blocks unauthorized access while preserving the workflows people depend on.

[Walk through the invoice example](docs/invoice-review.md) · [Explore the architecture](#architecture) · [Browse all 11 documents](Fixcerta_Documentation_Index.md) · [Read the full PDF](Fixcerta_Product_Documentation_v1_1.pdf)

> **Design study · v1.1**
> This repository contains requirements, architecture, research and a synthetic case study. There is no runnable service. The examples describe expected behavior.

## The invoice decision

Suppose a developer restricts every user to invoices they own. The rule blocks cross-company access, but it also revokes a permission that managers need.

| Request | Agreed policy | Owner-only patch |
| --- | --- | --- |
| A customer opens their own invoice | Allow | Allow |
| A manager opens a team member's invoice | Allow | **Deny — loses access** |
| A user opens another company's invoice | Deny | Deny |

The proposed **behavior contract** records the rule, its owner, the source of the decision and the cases that must pass. If the requirements disagree about team access, the billing owner resolves that question before anyone changes code. The [full six-case review](docs/invoice-review.md) also covers finance staff and users on unrelated teams.

## Architecture

In the proposed architecture, the control plane decides who may act, on which project, and for how long. Separate workers assess the application, prepare a candidate patch and verify it. A verification controller keeps the expected results outside the patch author’s workspace.

[![A trusted control plane coordinates durable records and scoped brokers. Assessment, patch authoring and verification each run in a separate environment.](docs/assets/architecture.png)](docs/assets/architecture.png)

*Figure 1 from the [system design](Fixcerta_04_Design.docx).* [Follow the evidence](docs/assets/evidence.png) · [Trace approval and publication](docs/assets/review.png)

### Failure handling and recovery

| Situation | Proposed response |
| --- | --- |
| An AI provider becomes unavailable | Consider another model only if its capabilities, data policy and permissions fit the job. Otherwise pause with the remaining budget and work recorded. |
| A worker resumes after its lease expires | Check its authority version before accepting progress. A replacement worker can continue from durable state without relying on the previous model's conversation. |
| A provider accepts a pull request but the response is lost | Look up the original operation before retrying. A durable outbox and stable delivery IDs let consumers recognize duplicate events. |
| The target branch moves during review | Compare the new revision with the verified base and rerun affected checks. Keep the earlier result attached to its original inputs. |
| A ticket closes after merge | Record the workflow event. A deployment claim still requires an identified build, a named environment and a retest. |

[Technical requirements](Fixcerta_03_TRD.docx) · [Tenant isolation and privacy](Fixcerta_06_Security_Privacy_Tenancy.docx) · [Integration workflows](Fixcerta_07_Integrations_Workflows.docx)

## What a reviewer can conclude

An organization can stop at an assessment report, ask for a proposed patch or request a verified change for human review. The same verification rules apply to an externally supplied patch.

1. **Assessment report.** Show what was checked, what remains uncertain and which observations support each finding.
2. **Proposed patch.** Preserve the original revision, the permitted edits and an isolated diff. Label missing checks explicitly.
3. **Verified pull or merge request.** Bind required results to the exact candidate, baseline, test environment and approvals. Human reviewers decide whether to merge.
4. **Deployment verification.** Only after release, identify the artifact running in a particular environment and check it there.

[See how the design handles missing checks or stale approvals](docs/invoice-review.md#when-the-evidence-changes).

## Inside the design package

The v1.1 specification defines **58 functional requirements**, **38 technical requirements**, **35 security requirements** and **15 integration requirements**. These counts describe the design scope. The [decision and risk register](Fixcerta_10_Decisions_Risks_Traceability.docx) lists open questions, including how to handle flaky checks and how to link source revisions to deployments.

Start with the [reading guide](Fixcerta_Documentation_Index.md) for the original documents, market research, operating-cost assumptions and proposed quality measures.
