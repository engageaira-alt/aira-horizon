# Horizon — from conflicting documents to a human decision

[Horizon overview](README.md) · [Research and evaluation](RESEARCH.md)

This synthetic scenario illustrates the intended integrated experience. It does not contain customer data, represent a live demo or establish production readiness.

## Current public example: PO-07

The official website and [Evidence Before Action whitepaper](https://aira-ai.com/en/whitepapers) present a fictional case involving an invoice that exceeds the order by €3,000. The example invites the reviewer to examine the relevant records, relationships and approval evidence. A cryptographic integrity check alone cannot establish that a price change was authorised.

The separate example below uses different illustrative amounts; it is not the PO-07 dataset. Neither example establishes production readiness or customer outcomes.

## A supplier invoice needs review

| Source | Illustrative amount |
| --- | ---: |
| Contract | €48,000 |
| Internal record | €48,000 |
| Invoice | €49,000 |
| Discrepancy | €1,000 |

**Question:** Why does the invoice differ from the agreed amount, and what should I check before approving it?

Horizon is designed to bring the question, relevant documents and evidence into one case. A reviewer can examine the amount difference and its source context, explore uncertainties and choose an appropriate next step.

| Stage | Intended experience |
| --- | --- |
| Ask | State the problem in natural language |
| Investigate | Compare relevant information and surface the discrepancy |
| Understand | Read an explanation; use Visual Grammar where relationships clarify the issue |
| Verify | Inspect supporting evidence and identify missing information |
| Decide | The authorised human chooses whether to seek clarification or take another appropriate action |
| Record | Preserve the decision rationale and relevant review evidence |

An apparent mismatch is not proof of wrongdoing. Amendments, scope changes, taxes or other context may explain the difference. Horizon does not automatically approve, reject or pay an invoice.

## When new information arrives

Suppose an amendment is received after the reviewer has recorded a decision. The intended Horizon experience helps the reviewer identify whether that amendment affects the earlier rationale, inspect the new source and decide whether the case should be reopened. The objective is to reduce unnecessary repetition without silently changing an authorised decision.

This follow-up illustrates the product direction, not a verified live capability.

## Evaluate the workflow

Potential pilot measures include review time, correctly detected and missed discrepancies, unsupported findings, source traceability and preservation of human authority. These are proposed measures, not customer outcomes.

[Return to Horizon](README.md)

---

Copyright © 2026 Arjen Wibbens / AIRA Systems. All rights reserved in AIRA-owned material unless expressly stated otherwise. Third-party rights and licenses remain applicable.

**AIRA Systems · Intelligence You Can Trust.**
