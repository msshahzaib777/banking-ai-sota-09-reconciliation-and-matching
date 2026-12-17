# 09 Reconciliation and Transaction Matching

Use cases: reconciliations (transaction, GL, cross-system), ADC and government settlements. A good early candidate: high volume, clear rules.

## 1. Problem framing

Most matches are deterministic (reference, amount, date). The value of ML/AI is in the residue: one-to-many and many-to-many matches, truncated or garbled narrations, timing differences, partial settlements. The agent proposes a match with a reason; a human approves; approved matches become training labels.

## 2. SOTA summary

Academic work is thin. Industry systems converge on the same hybrid: **rules first, then an ML or LLM judge on ambiguous candidates, with human approval** (Oracle trains on historical manual matches; Workday adds AI exception matching and suggests new rules; DualEntry uses an LLM for match/no-match on memo and vendor). The closest research areas are entity matching with pre-trained language models (Ditto) and LLMs for data wrangling. A 2025 study models the GL as a graph, with the largest gains on one-to-many matches (secondary source, unverified).

## 3. Recommended approach

1. Rules engine / RPA for exact and tolerance matches (target 85-95% auto).
2. Candidate generation (blocking on amount window + date window), then a LightGBM pairwise scorer trained on past manual matches.
3. LLM judge only for narrations and many-to-one cases; outputs match decision + reason; never auto-posts in the first release.
4. Learn new rules from repeated human decisions (rule suggestion).

## 4. Papers and references

| Year | Item | Key point | Tag |
|---|---|---|---|
| 2025 | Munoz, Jalili, Tafakori, graph-based ML for GL reconciliation, J. Finance and Data Science (secondary mention via [Rework](https://resources.rework.com/libraries/ai-for-finance/ai-bank-reconciliation)) | Biggest gains on one-to-many matches. Not verified at source | [V] |
| 2022 | Narayan et al., "Can Foundation Models Wrangle Your Data?", [arXiv 2205.09911](https://arxiv.org/abs/2205.09911) | LLMs for entity matching and data cleaning | [F] |
| 2021 | Li et al., Ditto: deep entity matching with pre-trained LMs, VLDB, [arXiv 2004.00584](https://arxiv.org/abs/2004.00584) | Pairwise matching baseline | [F] |

Vendor designs (documentation, no evaluation data): [Oracle Transaction Matching Assistance](https://docs.oracle.com/en/cloud/saas/readiness/epm/2026/epm-apr26/26apr-epm-wn-f42552.htm), [Workday AI Bank Reconciliation](https://doc.workday.com/admin-guide/en-us/financial-management/cash/bank-account-reconciliation-setup/concept--ai-bank-reconciliation.html), [Microsoft Business Central Copilot reconciliation](https://learn.microsoft.com/en-us/dynamics365/business-central/bank-reconciliation-with-copilot), [DualEntry Bank Match AI](https://docs.dualentry.com/accountants/core-financials/close-management/bank-match/bank-match-ai) [V].

## 5. Case studies

- No bank-published metrics found. Vendor claims (Nanonets, Solvexia, Ledge) have no evaluation data; do not cite.

## 6. POC metrics

Auto-match rate, false-match rate (must be near zero), exception backlog age, analyst minutes per exception, share of LLM suggestions accepted.

## 7. Risks and open questions

- A false match hides a real break: keep human approval and full audit trail.
- Need 6-12 months of reconciliation history with analyst decisions for training.

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
