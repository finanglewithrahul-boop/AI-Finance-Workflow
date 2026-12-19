# Workflow 1: Annual Report Q&A (source-only, cited, audited)

A prompt-based workflow that answers questions about a listed company's annual report using only the report text. Every figure carries a page and a tag: stated (S), calculated (C) or interpretation (I). Missing information is reported as NOT FOUND instead of guessed. Conflicts inside the report are flagged.

This is a research and learning project using public annual reports. It is not investment advice and does not make buy, sell or hold calls.

## What is in this repo
| Folder | Contents |
|---|---|
| prompt/ | The frozen prompt (v1.0, SHA-256 in FREEZE.md) |
| tests/ | The 15-question test set and the scoring method |
| results/ | CDSL in-sample results, raw model answers, summary table |
| logs/ | Audit logs: every figure checked against the report, every failure found |
| viewer/ | answer-viewer.html: open in a browser, paste an answer, see page references in a right-hand column and visuals |
| docs/ | Intent and blueprint catalog (question types and the answer format for each) |

## How it works
1. The model interprets the question, picks one of 13 answer blueprints (single fact, breakdown, trend, ranked list, checklist, timeline, for/against, reconciliation, key figures, statement analysis, explanation, not found), and responds in that format.
2. Each answer: header, conclusion, ranked points with amount, share and growth, page references, watch-outs, three follow-up questions.
3. Output modes: markdown, json or html.

## How I tested it
- Built and tuned the prompt on one company (CDSL FY2025-26).
- Checked each figure against the report text and logged correct or wrong.
- Turned every failure into a rule (see CHANGELOG.md), then froze the prompt.
- Out-of-sample test: same prompt, same questions, other companies (results/summary.md).

## Limits
- Tested mainly on one model and one company so far; small sample.
- Plain markdown cannot draw charts or right-align page numbers; use json or html output with the viewer.
- Page numbers come from text footers and need a manual check.
- Pass marks (90% accuracy, 8/10 format) are my own targets, not an industry standard.

## Compliance note
Public documents only. AI use is disclosed. No personalised advice or recommendations.
