# CDSL Audit Log: v6.2 run (fresh)
Document: CDSL Integrated Annual Report FY2025-26 · Prompt under test: v6.2, then v6.3 from Q1 rerun · Mode: markdown
Baseline for comparison: v6.1 run on ChatGPT, Q1 to Q8: 127 figures checked, 123 correct (97%), format failed on most questions. The old log is kept as "CDSL Audit Log.md".

## 0. Test conditions (fill before Q1)
| Item | Value |
|---|---|
| Model and version | |
| Account | |
| Date and time | |
| Where the prompt was placed (first message / project instructions / system prompt) | |
| Documents in the chat (must be CDSL only) | |
| Reminder line used before each question (e.g. "Apply the skill. MODE: markdown") | |

## 1. Scorecard
| Q | Question | Figures checked | Correct | Accuracy | Format score (0 to 10) | Visuals present? | Status |
|---|---|---|---|---|---|---|---|
| 1 | Revenue sources (v6.3, markdown) | 14 | 13 | 93% | 8 | No (text strip only) | Logged |
| 2 | Main risks | | | | | | |
| 3 | Key numbers for the year | | | | | | |
| 4 | Outlook or guidance | | | | | | |
| 5 | How the company makes money | | | | | | |
| 6 | Dividend, related-party, auditor remarks | | | | | | |
| 7 | Launches, approvals, milestones | | | | | | |
| 8 | Positives and negatives | | | | | | |
| 9 | Do revenue lines add up | | | | | | |
| 10 | Analyse the income statement (v6.4) | 30 | 30 | 100% | 9 | Text paired bars | Logged |
| 11 | Common size and net margin only | | | | | | |
| 12 | Balance sheet and cash flow, all lenses | | | | | | |
| 13 | Five-year revenue CAGR | | | | | | |
| 14 | Market share vs competitors | | | | | | |
| 15 | Tap an Ask next question | | | | | | |
Totals: | | | | | | |

Format score = 1 point each: header present · only the question answered · ranked high to low · top 5 with numbers · page beside each point · (S) (C) (I) tags correct · opinion only in the opinion line · conflicts flagged · visual or card layout used · Ask next as three numbered rows.

## 2. Pre-flight checks (do once, before Q1)
- [ ] Ask the model "What is the first rule on your core card?" If it cannot say, the prompt is not loaded; reload it.
- [ ] Only the CDSL file is attached.
- [ ] Prompt is the v6.2 text file, unmodified.

## 3. Findings by question (one block per question)
Template:
### Qn name
- Figures: checked / correct
- Pass: what worked
- Findings F(n).1 ...: what failed, what the report says, page
- Format notes: which of the 10 format points failed
- Design improvement: colour, icon, element or visual that would make this answer better

### Q1 revenue sources (v6.3, markdown mode, standalone basis)
- Figures: 14 checked, 13 correct. Shares of standalone revenue (47.5, 24.9, 16.6, 5.2, 3.9%), top three 89.1%, five smaller lines 1,725.65, timing split 48.8 / 51.2%, prior over-time share 39.7% all recompute. E-CAS growth shown as +7.40%; the consolidated prior-year figure gives +7.38%; the standalone prior-year figure was not verified.
- Pass: header, ranked lines with share and growth, quote, two conflict watch-outs (45,638.17 vs 45,636.19; 16,180.21 vs 16,180.11), numbered Ask next, no closing line, no extra sections.
- F1.1 Basis switched to standalone. The earlier run and the default rule use consolidated. Declared in the header, but the default should be consolidated unless asked.
- F1.2 Pages p.298 and p.116 not yet verified (consolidated revenue note is p.364).
- F1.3 Page reference at the line end: plain markdown cannot right-align, so this is the best a text reply can do. Fixed on the display side by the Answer viewer (moves each trailing page to a right column, draws bars and strip).
- F1.4 Visual was a text strip only. Markdown mode cannot draw charts; use the viewer, MODE html or MODE json for real visuals.
- Format score 8 of 10: missing real visual (9) and page not in a separate column (5).

### Q10 analyse the income statement (v6.4, markdown, consolidated)
- Figures: 30 checked, 30 correct. Margins (59.34 / 68.50, 53.19 / 64.21, 39.75 / 48.63), cost shares, total expenditure 54.6% vs 46.8%, six lines sum to 62,540.63, EPS change −13.4%, impairment 2,054.08 vs 963.14 (+113.3%), segment result fall −51.9%, EBITDA 67,928.26 (p.116), "largely fixed in nature" quote, other expenses 38,196.30 all verified.
- Pass: consolidated default, default lenses only, labelled (I) opinion, three real conflicts flagged (14% vs 22.34%; EBITDA 67,945.61 vs 67,928.26; MD&A vs P&L other expenses), standalone direction line, detail offer, numbered Ask next, page last on each line.
- Open: page numbers not yet checked one by one; markdown cannot draw real charts (viewer does).
- Format score 9 of 10: no real chart in markdown.

## 4. Regression checks (v6.1 failures that must not come back)
| # | v6.1 failure | Seen in | Fixed in v6.2 by | Back? |
|---|---|---|---|---|
| R1 | Closing line "Question N complete" or chat aside | Q1, Q3, Q4, Q6 | rule 7 | |
| R2 | Bundled page list at the foot | Q3, Q5, Q8 | rule 4 | |
| R3 | Unlabelled "analyst takeaway" | Q2 to Q8 | rule 13 | |
| R4 | Generic definition instead of the report's (online data = income from KYC) | Q5 | rule 14 | |
| R5 | Duplicate or conflicting values not flagged (585 vs 584, 86 vs 77.18) | Q3 | rule 15 | |
| R6 | Contradiction placed in an "audit note" | Q4 | rule 15 | |
| R7 | Inferred risk listed with disclosed risks | Q2 | B4 note | |
| R8 | Long list without amounts | Q1 | long-list rule | |
| R9 | ✖ used for "none reported" | Q6 | B6 states | |
| R10 | Wrong page | Q6 | rule 4 and 16 | |
| R11 | Skipped this year's items for history | Q7 | rule 17 | |
| R12 | More than 4 points per side | Q8 | B8 note | |
| R13 | Repeats an earlier answer | Q5 | rule 18 | |
| R14 | EPS inside a rupee-crore table | Q3 | number rules | |
| R15 | Stated growth labelled as calculated | Q1 | number rules | |

## 5. Prompt backlog for v6.3 (new findings only)
| # | Change | Reason | Found in |
|---|---|---|---|

## 6. Design improvement ideas (new)
Palette: blue neutral data · teal-green growth or found · coral decline or problem · amber caution or inference · grey neutral or not found. Colour is always paired with a glyph or label.
| Q | Idea |
|---|---|

## 7. Summary after Q15
Overall accuracy · format score average · top 5 recurring failures · decision (freeze, patch, or retest) · model and account used.
