# CDSL Audit Log (Workflow 1, Document Q&A)
Document: CDSL Integrated Annual Report FY2025-26 · Prompt under test: v6.1 · Model: ChatGPT (OpenAI), account and version to be logged by Rahul
Rule: figures are checked against the report text; format is checked against v6.1; every failure becomes a candidate prompt change.

## 1. Scorecard (updates after every question)
| Q | Question | Figures checked | Correct | Accuracy | Missed watch-outs | Format vs v6.1 | Status |
|---|---|---|---|---|---|---|---|
| 1 | Revenue sources | 21 | 21 | 100% | 2 | Partial | Logged |
| 2 | Main risks | 7 | 7 | 100% | 0 | Failed | Logged (corrected) |
| 3 | Key numbers for the year | 38 | 38 | 100% | 2 | Failed | Logged |
| 4 | Outlook or guidance | 8 | 7 | 88% | 0 | Partial (short, but no rail or Ask next) | Logged |
| 5 | How does the company make money | 17 | 16 | 94% | 0 | Partial | Logged |
| 6 | Dividend, RPT, auditor remarks | 9 | 7 | 78% | 2 | Partial | Logged |
| 7 | Launches, approvals, milestones | 13 | 13 | 100% | 0 | Partial | Logged (completeness gaps) |
| 8 | Positives and negatives | 14 | 14 | 100% | 4 | Failed | Logged |
| 9 to 15 | | | | | | | Waiting |
Running total after Q8: 127 checked, 123 correct (97%). Not an official result: small sample, one model; format compliance is scored separately. Not an official result: a small sample, one model, and format compliance is not counted in accuracy.

## 2. Findings by question
### Q1 Revenue sources
- Figures correct, including 18 categories, p.364.
- F1.1 Other sources listed with no amounts, shares or growth and not ranked (E-Voting 3,712.10 and E-Sign 2,031.89 should lead).
- F1.2 Missed watch-outs: p.199 says IPO/CA "increased by 1%" vs table −1.23%; Note 19.1 FY25 timing split 1,08,220.80 vs stated 1,08,228.26 (gap 7.46 lakh).
- F1.3 Mixed source tags: stated growth (S, p.196) labelled as calculated.
- F1.4 Meta-commentary at the end.
### Q2 Main risks
- 10 risk names, pp.52 to 55, ₹3 crore and April 15, 2025 correct.
- CORRECTION (audit error on my side): F2.1 and F2.2 were wrong. The report says on p.131 (secretarial audit mention): "SEBI vide its letter dated April 07, 2025, had advised the Company to deposit Rs 3,00,00,000" into the Investor Protection Fund. So "SEBI advised" and "page 131" were both correct. The transfer on April 15, 2025 is on p.129 to 130. Lesson: search the whole document before marking a claim wrong.
- F2.3 "Market activity risk" listed with disclosed risks; it is not one of the ten (an inference, unlabelled).
- F2.4 Answer far too long (five sections), no severity, no Ask next, unlabelled opinion.
### Q3 Key numbers
- All figures correct (PBT 608.99 includes the associate's share of loss, EPS is on profit attributable to shareholders).
- F3.1 Missed conflict: 585 depository participants (several places) vs 584 (MD&A).
- F3.2 Missed conflict: "assets exceeding ₹86 trillion" (MD&A) vs ₹77.18 lakh crore securities in custody (table). Different measure or date, not stated.
- F3.3 EPS placed in a ₹ crore table (per-share figures belong in their own line).
- F3.4 Five sections where v6.1 asks for hero and KPI cards, one table, an also-given line.
- F3.5 Unlabelled opinion ("Equity research interpretation", "analyst takeaway") must be (I).
- F3.6 Pages cited as a bundle (36 to 37, 58 to 59, 116 to 118, 198), not per point; cannot be verified.
- F3.7 No Ask next; closer "Question 3 complete".
- F3.8 The same answer was pasted twice in this chat; no new information.

### Q4 Outlook or guidance
- Core conclusion right: quantified company guidance NOT FOUND. GDP 6.8 to 7.2% (FY27) and global 3.1% (2026) correct, correctly labelled macro, not company guidance. Way Forward p.201 and MD&A pp.189 to 191 correct.
- F4.1 Source conflict handled badly: the report says "CDSL does not give forward-looking statements" (p.195, opportunities and threats) and also carries forward-looking cautionary statements (front pages, p.201). The answer put this in an "Audit note" instead of a watch-out line. My own pre-brief for this question overstated the first quote; the correct reading is that both statements exist.
- F4.2 Priorities list is a paraphrase: three items match Way Forward (technology infrastructure, market participation, investor awareness, diversifying services, ecosystem resilience); "improving digital adoption" and "strengthening regulatory compliance" are the model's wording, sourced from the Strategic Outlook (p.199) without citing it.
- F4.3 "Analyst takeaway" unlabelled (I). "Audit note" is meta-commentary.
- F4.4 Pages 44 to 45 cited, not verified; no per-point references; no Ask next.

### Q5 How the company makes money
- Amounts in crore (456.36, 239.54, 159.81, 149.52, 50.34), shares, total 1,144.92 and the other-income description all correct (pp.195 to 196, 364).
- F5.1 WRONG definition: "Online data charges: income from providing online data and information services". The report says "Online Data Charges, i.e., income from KYC" (MD&A p.199).
- F5.2 Line definitions for IPO/CA ("bonus, rights, stock splits") and issuer charges are the model's general knowledge, not the report's wording.
- F5.3 Cause-and-effect bullets ("more demat accounts, greater opportunity") and "asset-light" are unlabelled interpretation (I) and outside knowledge; not in the report.
- F5.4 Repeats Q1 almost line for line. A "how does it make money" answer should add the mechanism (who pays, for what) and the timing split: services at a point in time 67,317.01 lakh (58.8%) vs over time 47,174.86 lakh (41.2%), Note 19.1, p.364, which was not given.
- F5.5 Table has five rows while bullets above list a different five (E-CAS in the table, "Other services" in the bullets); no reference per row; no Ask next; "Analyst takeaway" unlabelled.

### Q6 Dividend, related-party and auditor remarks
- Right: dividend ₹12.75 recommended subject to approval; RPT at arm's length with no material conflicting RPT; unmodified opinion; key audit matter is IT systems and controls (pp.259 and 323); correct overall conclusion.
- F6.1 Page errors: dividend cited p.117, found on p.119 (Board's Report). "No audit qualifications" cited p.145, found on p.131 ("The Statutory Auditor's Report does not contain any qualifications, reservations or adverse remarks or disclaimers"). RPT cited pp.180 to 181; Board's Report p.133 also covers it and was not cited.
- F6.2 Status symbol confusion: "Audit qualifications ✖ — none reported". In the skill ✖ means NOT FOUND. Needs a third status: disclosed, none reported.
- F6.3 Missing depth: payout ratio 56.91% and outflow ₹26,647.50 lakh; RPT amounts (Note 33); "no frauds reported by auditors" (p.131) not mentioned; secretarial auditor report mentions SEBI's ₹3 crore advice; "unmodified opinion" sentence on p.183 not cited.
- F6.4 No Ask next, no per-row visual state, no opinion label problem this time (none given).

### Q7 Key launches, approvals and milestones
- All 12 year entries (1999 to 2026) match the timeline on pp.14 to 15, including T+0 in March 2024, e-CAS in 23 languages, 15 crore and 18 crore account crossings. The caution that "advised by SEBI" is not a formal approval is a good catch.
- F7.1 Completeness gap, old milestones: four entries on the same pages were skipped (2005: 10 lakh active accounts; 2012: 10,000 issuers admitted; 2015: 1 crore accounts; 2016: charitable trusts can receive donations as dematerialised securities).
- F7.2 Completeness gap, this year: the answer leads with history but skips the items the report highlights for FY2025-26: SEBI "no objection" to set up a business unit at GIFT IFSC (the only approval in the list), 3rd annual symposium (Feb 2026), investor-education comic series in 12 languages, demat account portability and closure automation, "CSD of the Year" award, 9 awards for CDSL IPF (p.16). For "approvals" the report-year items matter more than 1999.
- F7.3 Table of 12 rows is long for the concise view; the report year should lead, history behind "detail".
- F7.4 Page reference only as a block (pp.14 to 15); highlights-page items have no inferable page.
- F7.5 Formatting glitch: empty bullets under "Important audit observation"; "Analyst takeaway" unlabelled (I); no Ask next.
- F7.6 The model's own caution lines are headed "audit observation" (meta wording); should be a watch-out line.

### Q8 Positives and negatives
- All 14 figures correct (18 crore, 80%, +40.18% to ₹456.36 cr, net worth ₹1,959.78 cr +11%, DPS ₹12.75, PAT −14% to ₹455.08 cr, expenditure +23%, employee +28%, technology +43%, three falling revenue lines). Supporting themes (household savings, APIs, competition) exist in the report.
- F8.1 Exceeds the limit: 6 positives and 7 negatives; B8 allows 4 per side, ranked by materiality.
- F8.2 Material negatives missing: standalone PAT +1% vs consolidated −14%; the loss from the associate (₹410.35 lakh) behind PBT −12.4%; RONW fall 29.90% to 23.22%; other income −20%; EBITDA margin fall (72% to 54% over five years, standalone).
- F8.3 Material positives missing: no borrowings, operating cash flow ₹466.62 cr (consolidated), highest dividend declared.
- F8.4 "Recurring revenue base, relatively stable" is interpretation next to a +40% jump; unlabelled (I). "Overall analyst view" and the investor question are unlabelled opinion.
- F8.5 Page references bundled at the foot of each list; no per-point pages; no quotes; no Ask next.
- F8.6 No visual: a for/against card pair with green and coral heads would carry this faster.

## 3. Pattern across questions
- P1 v6.1 does not seem to be applied in that chat. No header block, no reference rail, no Ask next, no (I) labels, long sections. Check where the prompt was placed.
- P2 Numbers are accurate. Failures are in discipline: duplicates and conflicts not flagged, opinion unlabelled, pages not per point.
- P4 Where the report gives a definition, the model replaces it with generic knowledge (Q5). This is the riskiest failure type because it reads as correct.
- P5 Completeness: the model answers from the first section it finds (the history table) and misses the section most relevant to the question's period (Q7 highlights, Q5 timing split). Prompt should require a scope scan of the report-year sections first.
- P3 The model adds extra sections ("equity research interpretation", "what I would monitor") that nobody asked for.

## 4. Prompt changes (C1 to C17 were applied in v6.2 on Dec 19; later items go to v6.3)
| # | Change | Reason | Source finding |
|---|---|---|---|
| C1 | Duplicate metric rule: if the same metric appears twice with different values, show both with pages and flag as a watch-out | Missed 585 vs 584, 86 vs 77.18 | F3.1, F3.2 |
| C2 | No extra sections: never add interpretation, takeaway or "what I would monitor" unless asked or the blueprint needs a Financial opinion | Long answers | F2.4, F3.4 |
| C3 | Closing lines: forbid "Question N complete", "ready for next question", and any aside about chats or documents | Meta-commentary | F1.4, F3.7 |
| C4 | Long lists: top 5 with numbers, then "reply detail"; never list items without amounts | Q1 list | F1.1 |
| C5 | Per-point page references only; never a bundle of ranges at the bottom | Unverifiable pages | F3.6 |
| C6 | Inferred items (risks, drivers) never appear inside the disclosed list | Market activity risk | F2.3 |
| C7 | Stated vs calculated tag check per figure: stated growth is (S) with its page | Tag mixing | F1.3 |
| C8 | Make a short core version (about 400 words) for models that drop long prompts | Compliance drift | P1 |
| C10 | Contradictions inside the report (says X and not-X) go in a one-line watch-out with both quotes and pages, never in an 'audit note' | Q4 conflict | F4.1 |
| C11 | A paraphrase of management intent must cite the passage it comes from, or use its words | Priorities list | F4.2 |
| C12 | Definitions of revenue lines must use the report's own wording or a quote; no generic definitions | Online data wrong | F5.1, F5.2 |
| C13 | Repeated topic across questions: the new answer must add information not in the earlier one | Q5 repeats Q1 | F5.4 |
| C14 | Checklist uses three states: ✔ disclosed, ○ disclosed as none, ✖ not found; plus a coloured state chip per row | F6.2 | F6.2 |
| C15 | Page-check rule: before citing a page, confirm it from the passage's own page footer; give the primary location first | Page errors Q6 | F6.1 |
| C16 | Timeline: lead with items from the report's own fiscal year, older history behind 'detail'; each item gets a type (launch, approval, milestone, recognition) | F7.2, F7.3 | F7.2 |
| C17 | Scope-first rule: before answering, list every section that mentions the topic (highlights, MD&A, Board's Report, notes) and use the one matching the question's period | P5 | F7.2, F5.4 |
| C9 | Reword "SEBI advised" type paraphrases: use the report's verb or quote | Paraphrase drift | F2.1 |

## 4b. Design enhancements per question (colour, icon, elements, text, visual)
Palette: blue = amounts and neutral data, teal-green = growth or found, coral = decline or problem, amber = caution or inference, grey = neutral or not found. Always pair colour with a glyph or label.
| Q | Blueprint | Best combination |
|---|---|---|
| 1 Revenue sources | B2 + KPI | 💰 hero card (total, ▲5.8%). Category strip in five colours. Ranked rows with icon chips, share bar, growth glyph, page chip at right. Top 5 only; "detail" opens movers and the other 13 lines. Watch-out chips ⚠ for the 1% vs −1.23% conflict. |
| 2 Main risks | B4 ranked | ⚠️ hero "10 risks disclosed". Ranked rows with severity dot (🔴🟠🟡), one-line stated mitigation chip, page chip. A separate amber card "Analyst-inferred (I)" for anything not disclosed. Auditor's KAM shown as a linked chip on cyber risk. |
| 3 Key numbers | B10 | Hero (revenue) plus four KPI cards with green or coral deltas. One FY26 vs FY25 comparison bar for revenue, PBT and PAT. Ratios shown as small gauges with FY25 ghost marker. Per-share figures in a separate card. Two amber watch-outs (585 vs 584, 86 vs 77.18). |
| 4 Outlook | B13 + B5 | Grey "NOT FOUND" card with 🔭 icon and one-line reason. Below it, a blue card "Qualitative priorities" as chips (each with its page). A separate, clearly labelled grey card "Macro context, not company guidance" with the two GDP figures. Amber watch-out for the forward-looking contradiction. |
| 5 How it makes money | B12 + B2 | Flow diagram: payer → what is charged → CDSL (Issuers: annual fee; DPs: transaction fee; Intermediaries: KYC and services; Investors: e-CAS). Right of it, a donut of recognised at a point in time (58.8%) vs over time (41.2%). Revenue shares only as a small ranked strip, since Q1 covered it. |
| 6 Disclosure checklist | B6 | Checklist cards with state chips: green ✔ disclosed, grey ○ none reported, coral ✖ not found. Mini KPI cards: dividend ₹12.75, payout 56.91%, outflow ₹26,647.50 lakh. Auditor row: green seal "Unmodified", amber chip "KAM: IT systems and controls". Page chip on every row. |
| 7 Milestones | B7 timeline | Vertical timeline, newest first. A "This year" card on top (FY26 items) with icons: 🚀 launch, ✅ approval (only where the report says approval or no objection), 🏁 milestone, 🏆 recognition. Beside it a stepped line chart of demat accounts crossed: 10 lakh (2005), 1 crore (2015), 11+ crore (2024), 15+ crore (2025), 18 crore (2026), all stated, log scale labelled. Older years collapse under "detail". Amber caution chip for "advised by SEBI is not a formal approval". |
| 8 For and against | B8 | Two cards side by side: green "Supports" and coral "Cuts against", max 4 each, each point with a number chip and page chip. Under them a grey "Checks" strip: standalone vs consolidated direction, margin change, associate effect. One small comparison bar: PAT standalone +1% vs consolidated −14%. Opinion line tagged (I) in amber. |
Cross-cutting: one header band per question with segment icon; Ask next as three tappable numbered cards; "detail" as a single link, not a long list.

## 5. Test conditions to log each run
Model and version · account · date · where the prompt was placed (first message, project instructions, system prompt) · documents attached in that chat · mode used.
