# Intent and Blueprint Catalog v1 (starter, a hypothesis to test)

How to use: the skill matches a question to an INTENT (a type of question with slots), then uses the blueprint and visual in this table. Your 250 real questions become the TEST SET, not the skill body. Coverage of "80 to 90%" is a guess until you test it on real questions.

Blueprints: B1 single fact · B2 breakdown · B3 trend · B4 ranked list · B5 grouped points · B6 checklist · B7 timeline · B8 for and against · B9 verdict and working · B10 KPI tiles · B11 statement analysis · B12 explain · B13 not found.
Ordering rule everywhere: largest to smallest or most to least important, with share % and growth % on money lines.

## Tier 1: top segments (build and test first)

### A. Revenue and Performance 💰
| # | Intent | Sample phrasings | Slots | Blueprint | Visual |
|---|---|---|---|---|---|
| A1 | Revenue by source | "What are the revenue sources?" "Where does revenue come from?" | basis, period | B2 | donut + growth glyphs |
| A2 | Revenue by segment or geography | "Revenue by segment?" "India vs overseas?" | segment, period | B2 | donut or ranked bar |
| A3 | Revenue trend | "How has revenue grown?" "5-year revenue?" | metric, years | B3 | column + CAGR (interval count shown) |
| A4 | What drove the change in revenue | "Why did revenue rise?" "Biggest mover?" | period | B2 + mover bar | mover bar (C) |
| A5 | Key numbers for the year | "Key figures?" "Numbers for the year?" | basis | B10 | KPI tiles |
| A6 | Profit and margins | "Profit and margins?" "EBITDA margin?" | metric, basis | B3 or B11 | line for margins |
| A7 | Revenue quality (recurring vs market-linked) | "How much is recurring?" | period | B2 | stacked bar, if the report gives the split |
| A8 | Other income | "What is other income?" | period | B2 | ranked bar |
| A9 | Dividend and payout | "Dividend declared?" "Payout ratio?" | period | B1 or B3 | column |
| A10 | Order book, volumes, customer counts | "How many customers or accounts?" | metric | B3 | column |

### B. Financial Statement Analysis 📊
| # | Intent | Sample phrasings | Blueprint | Visual |
|---|---|---|---|---|
| B1 | Analyse income statement | "Analyse the P&L" | B11 (default lenses) | column + KPI tiles |
| B2 | Cost breakdown | "Cost split? people cost? tech cost?" | B2 on cost lines | ranked bar (cost % of revenue + growth) |
| B3 | Common size | "Common size" | B11 CS | stacked bar |
| B4 | Margin analysis | "Gross, operating, net margin" | B11 PR | line |
| B5 | Growth analysis | "YoY, QoQ, CAGR" | B11 G | column |
| B6 | Earnings quality | "Quality of earnings?" | B11 QU | table |
| B7 | Analyse balance sheet | "Analyse the balance sheet" | B11 (BS, LQ, LV) | donut or ranked bar |
| B8 | Liquidity and leverage | "Debt? current ratio?" | B11 | KPI tiles |
| B9 | Analyse cash flow | "Cash flow analysis" | B11 (CF, CC) | waterfall |
| B10 | Free cash flow and capital allocation | "FCF? capex? dividends?" | B11 FC, CA | waterfall or ranked bar |
| B11 | Working capital | "Receivable days?" | B11 WC | table |
| B12 | Returns | "ROE? ROCE? RONW?" | B3 or B11 RT | line |
| B13 | Reconcile numbers | "Does it add up?" | B9 | none |
| B14 | Segment or entity comparison (standalone vs consolidated) | "Standalone vs consolidated?" | B2 or table | paired bars |

### C. Business and Strategy 🏢
| # | Intent | Blueprint |
|---|---|---|
| C1 | What does the company do / how does it make money | B12 then B2 |
| C2 | Products and services | B5 |
| C3 | Competitive position and market share | B1 or B2, NOT FOUND if absent |
| C4 | Strategy and priorities | B5 |
| C5 | Key launches, approvals, milestones | B7 |
| C6 | Subsidiaries and group structure | tree (B5) |
| C7 | Capacity, capex plans | B2 or B1 |
| C8 | Industry size, growth and trends | B3 or B5 |
| C9 | Customers and concentration | B2 |

### D. Management Discussion and Outlook 🔭
| # | Intent | Blueprint |
|---|---|---|
| D1 | Outlook / guidance (numeric vs soft) | B5 (two groups) |
| D2 | Management's explanation of performance | B4 |
| D3 | Opportunities and threats | B8 |
| D4 | Management priorities for next year | B4 |
| D5 | Order or demand indicators | B3 |

### E. Notes to Accounts and Auditor's Report ⚖️
| # | Intent | Blueprint |
|---|---|---|
| E1 | Auditor opinion (qualified or unmodified) | B1 |
| E2 | Key audit matters | B4 |
| E3 | Accounting policy for X (revenue, leases, etc.) | B12 |
| E4 | Contingent liabilities | B2 |
| E5 | Related-party transactions (amounts) | B2 |
| E6 | Segment note | B2 |
| E7 | Exceptional or one-off items | B6 or B2 |
| E8 | Changes in accounting policy or estimates | B6 |

## Tier 2: middle

### F. Risks ⚠️
| # | Intent | Blueprint | Visual |
|---|---|---|---|
| F1 | Main risks | B4 ranked, severity dots | none |
| F2 | Mitigation for risk X | B12 | none |
| F3 | Cyber, regulatory or operational risk detail | B5 | none |
| F4 | Risk governance (who owns risk) | B1 or B6 | none |

### G. Governance and People 👥
| # | Intent | Blueprint |
|---|---|---|
| G1 | Board composition and independence | B2 or B1 |
| G2 | Key managerial personnel | B6 |
| G3 | Director and management pay | B2 |
| G4 | Committees and meetings | B6 |
| G5 | Employee count and attrition | B3 |
| G6 | Shareholding pattern | B2 (donut) |
| G7 | Pledged shares / promoter holding change | B6 |

## Tier 3: low frequency
- H. ESG and Sustainability 🌱: emissions, safety, CSR spend, diversity (B3 or B2).
- I. Regulatory and Compliance ⚖️: regulatory actions, penalties, SEBI/RBI compliance (B6).
- J. Statutory and Director's Report: AGM date, record date, auditor appointment (B1 or B6).

## Cross-cutting categories to add (high value, easy to miss)
- RED FLAGS: auditor qualifications, key audit matters, related-party growth, contingent liabilities, auditor changes, pledged shares, large one-offs, restatements. Blueprint B6 (checklist). Question: "Anything unusual?"
- YEAR ON YEAR (two reports): what changed versus last year: new risks, new related parties, dropped metrics, changed wording. Blueprint B5 with before/after. Build after the core is stable.
- DATA QUALITY and GAPS 🧩: "What is missing?" B6.

## Sector overlays (small add-on lists)
- Bank or NBFC: net interest margin, gross and net NPA, provision coverage, CASA, capital adequacy.
- Exchange, depository, registrar (the capital-markets set): volumes, accounts, issuer base, fee lines.
- Insurer: premium, combined ratio, solvency, embedded value.
- Manufacturer: capacity, utilisation, raw material cost, order book.
Keep one core catalog and a short overlay per sector.

## Test set rule
Write 250 real questions, label each with an intent from this catalog and the correct blueprint. Run the skill on 3 to 5 reports. Score three things per question: accuracy, citation validity, correct blueprint chosen. Unmatched questions become new intents.
