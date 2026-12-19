# Results summary (in-sample: CDSL Integrated Annual Report FY2025-26)
Model used for these runs: ChatGPT (OpenAI). Small sample, one model, one company. Figures are ticked by hand against the report text.

| Prompt version | Questions | Figures checked | Correct | Accuracy | Format |
|---|---|---|---|---|---|
| v6.1 | Q1 to Q8 | 127 | 123 | 97% | Failed on most: no Ask next, bundled pages, unlabelled opinion |
| v6.2/v6.3 | Q1 (rerun) | 14 | 13 | 93% | 8/10 |
| v6.4 | Q10 | 30 | 30 | 100% | 9/10 |

Typical findings: numbers were accurate; failures were discipline (flagging duplicates, labelling opinion, citing pages per point, using the report's own definitions). Each failure became a rule in a later version. See logs/.

## Out-of-sample test (frozen prompt, unchanged)
| Company | Type | Questions run | Figures checked | Correct | Accuracy | Format | Notes |
|---|---|---|---|---|---|---|---|
| (to fill) | | Q1, Q3, Q4, Q8, Q9, Q10 | | | | | |

Note: results/cdsl/claude-run-v5-draft-answers.md is an early unverified draft written with Claude on prompt v5; it is kept for history and is not counted in the accuracy table.
