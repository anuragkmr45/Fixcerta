[Fixcerta](../README.md) / [Document index](../Fixcerta_Documentation_Index.md)

# When an invoice fix breaks billing

**The proposed patch passes the cross-company check. Two legitimate billing workflows would still fail.**

This is a paper review of the synthetic example in [Behavior Contracts & Verified Remediation, section 9](../Fixcerta_05_Behavior_Verification.docx). The results below follow from the stated rules. No software was executed.

## What the billing owner approves

A customer can see their own invoices. A manager can see invoices for their team. Finance staff can read invoices across their organization. The standard invoice interface must keep organizations separate.

A reviewer finds an older note saying managers can only see their own invoices. Before editing, the reviewer asks the billing owner which rule applies, records the decision and its version, and identifies the affected API and web views. In this example the owner confirms team access.

## Six decisions for one patch

The candidate limits every role to records they own. Compare that rule with the approved behavior. Each example assumes a working service and a valid session.

| Person and requested invoice | Required | Owner-only rule |
| --- | --- | --- |
| Customer, own invoice | Allow | Allow |
| Customer, another customer's invoice | Deny | Deny |
| Manager, team member's invoice | Allow | **Deny** |
| Manager, unrelated team's invoice | Deny | Deny |
| Finance, another person's invoice in the same organization | Allow | **Deny** |
| Any of these roles, invoice in another organization | Deny | Deny |

**Decision — return the patch.** The three denied cases agree with policy. The manager and finance cases show what a review focused only on denials would miss. A time-out or expired login would leave the case inconclusive.

## Who can approve a change?

Fixcerta separates the urgency of a finding from the risk of changing product behavior. The design calls for classification during planning and a second review against the actual diff.

| Class | What changes | Who decides |
| --- | --- | --- |
| R0 | A narrow repair preserves agreed behavior | Existing policy may permit isolated work and verification. |
| R1 | A local behavior change stays within an approved tolerance | Apply stronger checks and any approval required by the organization. |
| R2 | A business rule would change or its meaning is unresolved | The authorized owner decides before the affected edit. |
| R3 | A structural change could have broad or irreversible effects | Default to design advice. Execution requires an explicitly reviewed, human-led scope. |

Changing managers' rights is an R2 decision. An approval to preserve access does not authorize removing it.

## What travels with a review

A reviewer needs the base revision and proposed diff, the applicable rule and its owner, test identities and environment, required checks, actual outcomes and known limitations. The verification controller protects the expected results from changes by the patch author.

[![The source and environment identify a finding. Approved behavior informs a fix plan. Each attempt has its own verification record before review, merge and a deployment-specific retest.](assets/evidence.png)](assets/evidence.png)

*Figure 2 from the [system design](../Fixcerta_04_Design.docx).*

## When the evidence changes

- **A required role is unavailable.** Keep the proposed diff and mark that check blocked. A missing finance account cannot establish that finance access still works.
- **The candidate changes.** Bind results to the new revision. Reassess any affected checks and approvals before publishing a verified change request.
- **The reviewer merges the patch.** Record the merge separately. Identify the artifact actually running in the target environment before reporting a deployed result.

[View the publication decision diagram](assets/review.png) · [Read the product requirements](../Fixcerta_02_PRD.docx) · [Back to the repository](../README.md)
