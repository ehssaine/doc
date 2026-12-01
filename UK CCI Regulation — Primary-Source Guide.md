# UK CCI Regulation — Primary-Source Guide

Nov 30, 2026 · @El Mahdi HSSAINE

## Sources and how to read this

Every rule below is cited to DISC as made by the Consumer Composite Investments Instrument 2025 (FCA 2025/52), in force 6 April 2026. As at 30 November 2026, the online DISC chapters show "last updated 06/04/2026". One later change exists: [FCA 2026/18](https://api-handbook.fca.org.uk/files/instrument/DISC/FCA%202026/18-2026-04-06.pdf), which amends DISC TP 2 only.

| Source | Used for | Binding? |
| --- | --- | --- |
| [SI 2024/1198](https://www.legislation.gov.uk/uksi/2024/1198), CCI (Designated Activities) Regulations 2024 | Statutory definition and designated activities | Yes |
| [SI 2025/1347](https://www.legislation.gov.uk/uksi/2025/1347/contents/made), amendment order | Temporary exemptions for the transition | Yes |
| FCA 2025/52, Annex K (DISC), as printed in Appendix 1 of [PS25/20](https://www.fca.org.uk/publication/policy/ps25-20.pdf) | Every DISC rule reference | Yes |
| PS25/20 chapters 3 to 8 (the FCA's feedback responses to [CP24/30](https://www.fca.org.uk/publication/consultation/cp24-30.pdf) and [CP25/9](https://fca.org.uk/publication/consultation/cp25-9.pdf)) | The "why" for each rule | No (statement of reasons) |
| EU PRIIPs RTS, [Delegated Reg 2017/653](https://eur-lex.europa.eu/eli/reg_del/2017/653/2023-01-01/eng), consolidated 1 Jan 2023 | Comparison only | EU, not UK |

**Citation convention.** "DISC 5.6.5R" means the made rule. "PS 5.19" means a paragraph of the FCA's feedback response. Anything marked **\[unverified\]** has no rule citation yet. Check it before you rely on it.

**Limits of this edition.** The online Handbook pages render only in a browser, so the text was read from the made instrument in the PS. Two items are images in that PDF and could not be read: the volatility formula (DISC 5.2.4R) and the VeV formula (DISC 5.3.2R(4)). The CP feedback was read through the FCA's own summaries in the PS, not the raw response tables. A reviewer should close both gaps (section 9).

## 1. Scope

A product is a CCI if it falls in one of the ten categories in DISC 1A.2.1R, is not excluded, and is made available to UK retail investors.

**Rule.**

- Statutory base: an investment or insurance contract whose payout fluctuates with reference values or with assets the investor does not buy directly (SI 2024/1198 reg 4(1)). Pensions, plain deposits and some government debt are excluded (reg 4(2)).
- Designated activities: manufacturing, advising on, offering or selling a CCI to a UK retail investor (reg 5(1)). "Manufacturing" includes changing a term or feature of a CCI (reg 5(2)(c)).
- The ten DISC categories: structured deposits, structured products, structured finance products, derivatives or instruments embedding them, linked debt securities (1A.2.2R), fund units, CoCos, CFDs, IBIPs, and a catch-all (j) (DISC 1A.2.1R).
- Debt securities are in scope if interest, principal or default risk is linked to indices, instruments, commodities, FX or connected investments (1A.2.2R). Those whose default risk depends mainly on commercial activity are out (1A.2.3R).
- The 1A.2.6R exclusions apply only to products caught by the catch-all (j): plain vanilla listed bonds, protection-only insurance, deposits, pensions, funeral plans, ACS and QIS units, and listed equity shares.
- Non-retail opt-out: communications state the product is for professional clients or eligible counterparties only, are directed only at them, and the distribution strategy fits that market (DISC 1A.1.12R). Then no product summary is needed (1A.1.13G).
- Transition: from 6 April 2026 to 7 June 2027, a manufacturer may produce a product summary or keep the KID or KIID it used on 5 April 2026 (DISC TP 2.1R, TP 2.2R(1)). UK-listed closed-ended companies need no disclosure document during the transition (TP 2.2R(4)).

**Why.** The FCA's own reasons for the scope changes sit in a part of PS25/20 not yet read for this edition. **\[unverified\]:** the reasoning behind dropping the £50,000 minimum-investment test is still to be cited.

**Ambiguity and proposed reading.**

- *Order of tests.* 1A.2.6R excludes only what (j) catches. A product that also fits (a) to (i) cannot use those exclusions. Proposed reading: test (a) to (i) first, and use 1A.2.6R only for catch-all products.
- *"Reasonable steps" in the opt-out.* No threshold is given. Proposed reading: treat the opt-out as a recorded product-governance decision, never a data flag.

&#91;embedded content: scope decision tree · SI 2024/1198 and DISC 1A, TP 2\]

A product in categories (a) to (i) skips the catch-all and exclusion tests and goes straight to the opt-out. That is the proposed reading of the order of tests above.

**Library mapping.** Scope is not a calculation. The library should take `is_cci`, `category` and `regime` (`CCI` or `KID_TRANSITION`) as validated inputs from product governance. It should refuse to produce outputs when `is_cci` is false or `non_retail_optout` is true.

## 2. Roles

The manufacturer alone owns the product summary and core information. The distributor passes them on unchanged and is allowed to rely on them.

**Rule.**

- Anyone who makes a material contribution to manufacturing is a manufacturer (DISC 2A.1.5R). Co-manufacturers record their roles in a written agreement, which may make one of them solely responsible for the summary and core disclosures (2A.1.6R to 2A.1.7R).
- Firms in the chain share accurate, timely information, either proactively or on reasonable request (2A.1.1R, 2A.1.4R).
- Before distribution, the manufacturer gives each distributor the summary, the core information, and information on target market, value, risks (including for vulnerable investors) and distribution strategy (2A.2.1R).
- A distributor must not sell to a retail investor without an up-to-date summary. It provides a durable-medium copy before the investor is bound, and takes reasonable steps to promote engagement (2A.3.1R). Execution-only, discretionary and chain cases are modified (2A.3.3R to 2A.3.6R).
- Distributors may reasonably rely on manufacturer information (3.3.6R to 3.3.8G). Any firm that spots an error must act: the preparer corrects it, and anyone else raises it with the preparer and tells the chain (3.4.1R). Pausing distribution may be appropriate (3.4.3G).

**Why.** Most CP respondents opposed letting distributors edit the summary (PS 3.11). The FCA made it the manufacturer's sole responsibility, and says this also lowers distributors' one-off cost (PS Annex 1 paras 4, 18).

**Ambiguity and proposed reading.**

- *"Material contribution"* (2A.1.5R) is not defined. Proposed reading: anyone who sets a parameter feeding the score, costs or payoff (for example, a structurer or a white-label host) counts.
- *Consumer Duty co-manufacturer guidance* was still to be consulted on in H1 2026 (PS 3.x response). Status as at 30 Nov 2026 is **\[unverified\]**.

**Library mapping.** Store `responsible_manufacturer_id` per product and per output version. Every output file should carry the data cut-off date and a methodology version, so that 3.4.1R corrections can be traced.

## 3. Product summary and machine-readable file

There is no template and no page limit. The fixed points are the title, consistency with the core information, the 1–10 score scale, annual review, and a free CSV-grade file for distributors.

**Rule: product summary.**

- A short, concise English document titled "product summary". It is separate from marketing material and self-contained on nature, objectives, risks and costs (DISC 3.1.1R). It must meet investors' information needs and be clear, fair and not misleading (3.1.2R).
- It must be consistent with the core disclosures and the product terms (3.1.4R). It may adapt or summarise core information, but prescribed presentations may only be supplemented, never replaced (3.3.1R to 3.3.2R).
- General product information is listed in DISC 4.1.1R: name, ISIN or other identifier, manufacturer, characteristics, complaints, compensation cover, holding period and early-exit fees. 4.1.3R adds fund-specific items.
- Review at least every 12 months (3.2.2R). Review out of cycle after a material change to objectives or strategy, or after market events that could materially change the risk profile (3.2.4R). A score on a class boundary is not on its own a trigger (3.2.5G). Keep each version for 3 years (3.2.6R).
- Share classes: one summary per class, a combined document (2A.4.7R), or a representative class if the choice is fair and documented (2A.4.8R). Keep that record for 3 years (2A.4.9R).

**Rule: machine-readable file.**

- Information reasonably capable of machine-readable form goes to distributors free of charge, in an easily accessible place on the manufacturer's website (DISC 3.5.2R). Machine-readable means processable by computer without specialist software (3.5.2R(3)). CSV is enough (3.5.4G).
- Beside the files: instructions, the date of the core disclosures or latest revision, and the rationale for any score downgrade (3.5.3R).
- Not required where only the manufacturer or its associates distribute (3.5.5R). AFMs file the summary for each UCITS and NURS with the FCA (3.5.1R).

**Why.** Respondents split between comparability (template, fixed headings, page limit) and flexibility. The FCA kept a mix and adopted no template (PS 3.10 to 3.14). It kept the file so distributors get standardised data, and judged the extra cost minimal because CCIs are already in MiFID data flows (PS 3.5 to 3.6, Annex 1 paras 15 to 17).

**Ambiguity and proposed reading.**

- *No field list.* DISC gives no schema for the file. Proposed reading: one row per share class, one column per DISC 4/5/6/7 quantity, each column named with its rule reference, until an industry template exists. **\[unverified\]:** whether a UK trade-body template has been published.
- *"Reasonably capable"* of machine-readable form. Proposed reading: every number and every enumerable field. Narrative stays in the summary only.

**Library mapping.** Produce one versioned output object per share class and cut-off date. Render the CSV from it, with headers tied to rule references. Write the 3.5.3R metadata (revision date, downgrade rationale) into the same object.

## 4. Costs and charges

Show four figures: entry, exit, ongoing and, where relevant, investee closed-ended fund costs. Each is a percentage of the assumed investment amount plus a cash amount rounded to the nearest pound. Explicit transaction costs are shown separately and are never aggregated.

**Rule.**

- Every cost goes in exactly one category: one-off entry, one-off exit, ongoing, or transaction (DISC 6.1.2R). 6.1.1R also names performance fees and carried interest.
- Basis: the applicable assumed investment amount, over the preceding 12 months, gross of taxes such as stamp duty (6.2.1R). Exceptions: transaction costs, known fixed future costs, and products maturing within 12 months, which use whole-life costs (6.2.2R). Non-sterling products are converted to sterling and the FX rate stated (6.2.3R).
- Presentation: (a) entry, (b) exit, (c) ongoing, (d) investee CEIF ongoing costs. Each is shown as a % and in £ (6.3.1R(1)). Zero figures may be omitted (6.3.1R(2)).
- Ongoing costs look through to investee funds and products (6.4.5R(1)). For IBIPs they include the cost part of biometric premiums (6.4.5R(2)). Investee CEIF costs need not be aggregated, but must be disclosed under (d) (6.4.6R, 6.4.7G).
- Transaction costs are explicit costs only: commissions, exchange fees, stamp duty, taxes and so on (6.5.1R). They are annualised as an average over the previous 36 months, or estimated if the history is shorter (6.5.2R). They are shown as a % of the assumed amount (6.3.5R).
- Performance fees and carried interest: a plain-English explanation, the terms and benchmark, and an example on a £10,000 investment (6.3.6R to 6.3.8R). New products estimate their costs and update them at review (6.2.6R to 6.2.7G).

**Why.** Consumer testing showed people value one headline figure, so the FCA chose an ongoing figure in % and in cash (PS 4.3 to 4.5). It dropped implicit costs and kept explicit transaction costs as a separate figure because they differ in nature. It classes bid-ask spreads as implicit and mark-ups as explicit (PS 4.6 to 4.11). CEIF costs are disclosed but kept out of the ongoing figure (PS 4.12 to 4.15).

**Ambiguity and proposed reading.**

- *"Applicable assumed investment amount"* is a Glossary term whose £ value was not in the text read. **\[unverified\]:** £1,000 or £10,000. It drives every cash figure, so it must be pinned down first.
- *OCF name.* The PS calls the headline the "ongoing charge figure". The made rules read here speak of "ongoing costs". Proposed reading: same quantity, so label output fields with the rule term.
- *CEIF method.* The PS describes a weighted-average cost-to-NAV ratio (PS 4.12 to 4.15), but no method appeared in 6.4.6R as read. Proposed reading: holdings-weighted sum of each CEIF's latest ongoing-cost ratio. Mark it as house methodology.
- *Spread vs mark-up* on bonds and OTC deals. Use the PS split, and log the trades where the split is a judgement call.

**Library mapping.** Inputs: fee schedule, 12-month expense ledger, holdings with look-through cost ratios, 36 months of explicit trading costs, average net assets, FX rate. Steps: classify each line (one category only), annualise, look through, split out CEIFs, convert to GBP, then compute % and rounded £. Edge cases: fund under 12 or under 36 months old (estimate and flag), zero categories, non-GBP class, fund-of-funds with a CEIF sleeve.

## 5. Risk and return score

The score is a whole number from 1 to 10, built in two steps. First comes an initial score: 10-year volatility mapped to a band, VeV for structured products, or a pre-set score. Then the manufacturer adjusts it, including a mandatory +1 for low liquidity (DISC 5.1.2R, 5.1.3R).

**Rule: initial score.**

- Data: weekly prices, or monthly if weekly data is not reasonably obtainable. The source may be the product's own record, simulated history from the underlying or reference assets, or a benchmark with a reasonably similar mandate. The record covers 10 consecutive years ending no earlier than 60 days before preparation or review (5.2.1R).
- Under 10 years: simulate the missing part, or use a benchmark if simulation is reasonably impossible (5.2.2R). The pricing, simulation and benchmark basis must be consistent across the whole period. Adjust for flows and smoothing where relevant (5.2.3R).
- Formula: annualised volatility over T non-overlapping periods of 1/m years, around the arithmetic mean. Weekly: m = 52, T = 520. Monthly: m = 12, T = 120 (5.2.4R). The formula itself is an image in the PDF. The form below is **\[unverified\]** against that image:

```latex
\sigma = \sqrt{\frac{m}{T-1}\sum_{t=1}^{T}\left(r_t-\bar r\right)^2}
```

- Structured products: daily data on the underlyings (weekly or monthly as a fallback) over 10 years (5.3.1R). Simulate at least 10,000 bootstrap or Monte Carlo paths, drift-adjusted to the current forward (5.3.3R, 5.3.4R). Take the 97.5th-percentile worst discounted payout as VaR and convert it to VeV over the holding period T (5.3.2R).
- Banding (5.4.1R):

| Score | Annualised volatility |
| --- | --- |
| 1 | 0% to <0.5% |
| 2 | 0.5% to <2% |
| 3 | 2% to <5% |
| 4 | 5% to <9% |
| 5 | 9% to <12% |
| 6 | 12% to <16% |
| 7 | 16% to <20% |
| 8 | 20% to <30% |
| 9 | 30% to <50% |
| 10 | 50% and above |

- Pre-set scores of at least 9: CFDs, CoCos, derivatives, VCTs, EIS, any product with a volatility track record under 5 years, and products with significant leverage, possible loss above the amount invested, or pricing less often than monthly (5.5.1R). Structured deposits score 1 (5.5.2R).

**Rule: adjustments.**

- Assess whether the initial score is fair. Upgrade if it may lead investors to underestimate risk, given the material risks in 5.1.4R (credit, operational, leverage, fixed terms and others) (5.6.1R).
- Downgrade only cautiously, where the window holds extreme anomalies. A larger downgrade needs at least 90% capital protection in all market conditions and must still reflect counterparty risk. Document the reasons (5.6.3R) and publish the rationale with the file (3.5.3R). A downgrade is normally inappropriate for 5.5.1R products (5.6.4G).
- Low liquidity adds +1 on top of any other adjustment. Low liquidity means (a) delay or extra cost to exit, or (b) the product is a FIIA, or 50% or more of its assets are inherently illiquid for at least 3 consecutive months in the last 12, or are permitted to be. Fund shares regularly traded on a UK RIE, UK MTF or recognised overseas exchange are carved out of (b). No uplift applies if the score is already 9 or more (5.6.5R).
- If an investor could lose more than they invested, the score is 10 (5.6.6R). The final score is a whole number (5.6.7G). Keep records for 5 years (5.6.8R). Show the score on a horizontal 1–10 scale (5.7.1R).

&#91;embedded content: risk and return score · initial score, then adjustments in rule order\]

The liquidity uplift is checked after any manual upgrade or downgrade, so a downgrade cannot cancel it. The loss-exceeds-investment rule overrides everything above it.

**Why.** The window moved to 10 years to match past performance, with simulation filling gaps (PS 5.2, 5.6 to 5.8). The 1–10 scale was kept for familiarity and slightly better comprehension in testing (PS 5.13 to 5.15). The CP's automatic score of 9 for illiquid products became at least +1, with no double-counting and an exemption for exchange-traded vehicles (PS 5.19 to 5.21). VCTs and EIS were kept at 9 for early-stage risk. Structured products moved to VeV after feedback (PS 5.16 to 5.25).

**Worked edge cases** (illustrative numbers):

| Case | Facts | Treatment | Score path |
| --- | --- | --- | --- |
| Short history | Fund launched 6 years ago, weekly NAVs | 312 own weeks plus 208 simulated weeks from the underlyings, or a benchmark if simulation is impossible (5.2.2R). Same basis throughout (5.2.3R) | Volatility 10.4% gives 5. No adjustment. Final 5 |
| Very short history | Fund launched 3 years ago | Is the "track record" in 5.5.1R(6) the product's own, or own plus simulated? Open question Q1 | Own only: at least 9. Including simulation: banded normally |
| Band boundary | Computed volatility of 8.9996% | Never round before banding. 4 if below 9.0000%. No out-of-cycle review just for sitting on a boundary (3.2.5G) | 4. Re-test at next annual review |
| Illiquid fund | Property OEIC, 60% direct property for 12 months, volatility 7% | 7% gives 4. Uplift under 5.6.5R(b) | 4 plus 1 gives 5 |
| Listed CEIF | Investment trust holding private equity, shares traded on the LSE daily | Exchange carve-out removes (b). Which price series to use (share price or quarterly NAV) is open question Q3. Quarterly NAV would trigger 5.5.1R(7) | Share price at 24% volatility gives 8. Possible 5.6.1R upgrade for valuation risk |
| Near the cap | Leveraged product with initial score 9 | No liquidity uplift at 9 or above (5.6.5R). 10 if loss can exceed the investment (5.6.6R) | 9 or 10 |

**Library mapping.** Inputs: price series with frequency flag and source tag (own, simulated, benchmark), proxy mapping, liquidity facts (FIIA flag, illiquid share by month, listing venue), product flags for 5.5.1R, manual adjustment with rationale. Steps: pick method (5.1.3R), assemble 10 years ending at most 60 days before the date, compute T returns, annualise, band, apply pre-set floor, apply adjustments in order (5.6.3R, 5.6.5R, 5.6.6R), cap at 10, emit score plus audit trail. Edge cases: gaps and stale prices, frequency switch mid-window, splits and distributions, smoothing, missing weeks at year-end, a window cut exactly 60 days before.

## 6. Past performance

Past performance is a line graph of a hypothetical £10,000, net of costs, with at least one point at each month-end. It covers the shorter of 10 years or the product's life, with prospectus benchmarks shown for UCITS and NURS.

**Rule.**

- Period: the shorter of 10 consecutive years or the whole life since manufacture, ending no earlier than 60 days before preparation (DISC 7.1.1R(2)). With no history the graph is not required, but a DISC 5 narrative is (7.1.1R(3), 7.1.2G). Under 3 months, the graph may be replaced by an insufficient-data statement (7.2.3R).
- Graph: a hypothetical £10,000 invested at the start of the period, with at least one point on the last day of each month, net of costs (7.2.4R). Non-sterling products use a similar amount divisible by 1,000 (7.2.4R(2)). Income is assumed reinvested (7.1.3R). Linear y-axis, whole-number currency values (7.2.5R).
- Warnings: past performance is not a guide to the future, plus an extra warning for periods of a year or less (7.2.2R).
- Benchmarks, UCITS and NURS: target and constraining benchmarks named in the prospectus must be shown. A comparator is optional but must match the prospectus. The choice must be explained (7.3.2R to 7.3.6R). Other funds and IBIPs: optional, but if omitted, explain why and how to judge performance (7.4.1R to 7.4.5R).
- Material change: mark the date on the graph with a warning. Earlier benchmarks must match the objectives then in force (7.5.1R to 7.5.2G). Feeders use their own data, not the master's (7.5.3R). A simulated benchmark is allowed only if it aids understanding and complies with COBS 4.6.6R (7.5.4R to 7.5.5G).

**Why.** Respondents asked for monthly rather than quarterly points, and the FCA agreed. It removed the requirement to show pre-merger performance and mirrored COBS 4.5.12 to 4.5.14 for benchmark changes (PS 6.2 to 6.12). COBS 4 will be realigned. Until then, COBS 4.6.2R to 4.6.5G do not apply to performance in a product summary (PS 8.6).

**Worked edge cases.**

| Case | Treatment | Library effect |
| --- | --- | --- |
| Fund launched 4 years ago | Graph covers 4 years of own data only. No simulated pre-launch line for the product, even though the risk score simulates 6 years (7.1.1R vs 5.2.2R) | Two different windows for the same product. Never reuse the risk series for the graph |
| Benchmark changed in 2023 | Mark the change date with a warning. Pre-2023 segment uses the old benchmark, consistent with the old objectives (7.5.1R to 7.5.2G) | Benchmark as a dated series of (index, from, to), chain-linked at the switch |
| Objective changed, no benchmark | Mark the date with a warning. Explain how to judge performance (7.4.4R) | `material_change_dates[]` independent of benchmark |
| USD share class | Line starts at 10,000 USD, not £10,000 (7.2.4R(2)) | Amount by currency, and no FX conversion of the line \[unverified: whether a sterling-equivalent is also needed\] |

**Ambiguity and proposed reading.**

- *"Net of costs"* (7.2.4R(3)) does not say whether entry and exit charges are deducted. Proposed reading: NAV-to-NAV, ongoing and transaction costs only, with one-off costs disclosed in DISC 6. Open question Q5.
- *Month-end point when the last day is not a pricing day.* Proposed reading: use the last available NAV on or before the month-end, and record the date used.

**Library mapping.** Inputs: NAV series, distributions, benchmark segments, change dates, currency. Steps: set the window, rebase to the start amount, reinvest income, resample to month-ends, rebase the benchmark identically, attach markers. Tests: a month-end on a holiday, a distribution on a month-end, a zero-length benchmark segment.

## 7. Rule-by-rule diff against EU PRIIPs

The biggest changes for a library are in risk and costs. CCI drops the credit-risk matrix, the Cornish-Fisher VaR, performance scenarios and implicit costs. It adds a 10-year window, a 10-band scale and a liquidity uplift. EU references are to the consolidated [RTS 2017/653](https://eur-lex.europa.eu/eli/reg_del/2017/653/2023-01-01/eng).

| Topic | EU PRIIPs (RTS 2017/653) | UK CCI (DISC) | Library impact |
| --- | --- | --- | --- |
| Document | Prescribed template, at most 3 A4 sides (Annex I) | No template, "short and concise" (3.1.1R) | Output data, not layout |
| Scale | SRI 1–7 = MRM × CRM matrix (Art 3(2)(a); Annex II pt 52) | 1–10, no credit matrix. Credit risk feeds a 5.6.1R upgrade instead (5.4.1R, 5.1.4R) | Delete the CRM engine. Add an upgrade hook |
| Market risk measure | VaR-equivalent volatility at 97.5% over the RHP (Annex II pt 1) | Plain annualised volatility (5.2.4R). VeV only for structured products (5.3.2R) | New core estimator. Keep VeV for structured products only |
| Bands | 7 MRM classes: <0.5, 5, 12, 20, 30, 80% (Annex II pt 2) | 10 bands: <0.5, 2, 5, 9, 12, 16, 20, 30, 50% (5.4.1R) | New boundary table and boundary tests |
| History | 5 years. Daily at least 2y, weekly 4y, monthly 5y (Annex II pts 9–10) | 10 years weekly, monthly as a fallback, gaps simulated (5.2.1R–5.2.2R) | Longer series, proxy engine |
| Short or unpriced | Category 1 gives MRM 7. Monthly-only pricing +1 class (Annex II pts 8, 15, 18) | At least 9 for <5y track record or pricing less often than monthly (5.5.1R) | Floor logic |
| Liquidity | Warning under the SRI (Annex III pt 3). Discretionary increase (Annex II pt 52a) | Mandatory +1 (5.6.5R) | New liquidity inputs |
| Simulations | At least 10,000 (Annex II pt 19) | At least 10,000, with replacement (5.3.3R) | Reuse |
| Performance | Four scenarios: stress, unfavourable, moderate, favourable (Annex IV) | No scenarios. A 10-year £10,000 line versus benchmark (DISC 7) | Retire the scenario engine for CCI outputs |
| Transaction costs | Explicit plus implicit, arrival price at mid (Annex VI pts 7–14) | Explicit only, 36-month average, shown separately (6.5.1R–6.5.2R) | Drop slippage. Separate field |
| Cost headline | Reduction in yield and cost tables \[unverified: Annex VI Part 2 and Annex VII not read\] | % and £ per category (6.3.1R) | New aggregation |
| Example amount | EUR 10,000 (Annex V Part 3) | £10,000 for graph and fee examples (7.2.4R, 6.3.6R). Cost basis: open question Q2 | Currency-aware amounts |

PRIIPs past-performance details for UCITS-type funds (Annex VIII) were not read, so they are left out rather than guessed.

## 8. Traceability matrix

Each calculable rule maps to one input, one step and at least one named test. A rule with no test is not implemented.

| Rule | Requirement | Data input | Calc step | Test case |
| --- | --- | --- | --- | --- |
| 5.1.3R | Pick the method | Product type, structured flag, 5.5 flags | Dispatch: volatility, VeV or pre-set | One product of each type routes correctly |
| 5.2.1R | 10y window ending at most 60 days before the date | Price series, preparation date | Slice the window. Reject if the end is more than 60 days old | End at 59, 60 and 61 days |
| 5.2.1R | Weekly, monthly as fallback | Frequency flag | Resample to weekly, else monthly | Weekly gives T=520. Monthly gives T=120 |
| 5.2.2R | Fill gaps by simulation, else benchmark | Proxy map, underlying prices | Splice simulated or benchmark segment | 6y own plus 4y simulated has no jump at the join |
| 5.2.3R | Consistent basis, flow and smoothing adjusted | Flows, smoothing flag | De-smooth or adjust | Smoothed series volatility rises after adjustment |
| 5.2.4R | Annualised volatility, arithmetic mean | Returns | σ per formula (form unverified) | Matches a hand calculation to 1e-10 |
| 5.3.2R–5.3.4R | VeV at 97.5%, at least 10,000 paths, drift to forward | Daily underlyings, rates, yields, RHP | Bootstrap, payoff, discount, VaR, VeV | Seeded run is reproducible. N < 10,000 rejected |
| 5.4.1R | Band to 1–10 | σ | Lower bound inclusive, upper exclusive | 0.4999, 0.5, 8.9999, 9.0, 49.9999, 50.0% |
| 5.5.1R | Floor of 9 | Product flags, track-record length | max(score, 9) | VCT with 3% volatility gives 9 |
| 5.5.2R | Structured deposit = 1 | Flag | Set 1 | Any input gives 1 |
| 5.6.3R | Downgrade, documented | Manual delta, rationale | Apply only with rationale and 90% protection flag where larger | No rationale is rejected |
| 5.6.5R | +1 low liquidity unless at least 9 | FIIA flag, monthly illiquid %, listing venue | 3 of last 12 months at 50% or more, then +1 | 49.9%, 50%, 2 vs 3 months, listed exempt, 9 stays 9 |
| 5.6.6R | Loss above investment = 10 | Flag | Set 10 | Overrides all |
| 6.1.2R | One category per cost | Cost ledger | Classify | Duplicate classification raises |
| 6.2.1R–6.2.3R | 12 months, gross, GBP | Ledger, FX rate | Annualise, convert | Non-GBP class reports the FX used |
| 6.3.1R | % and £ rounded | Assumed amount (Q2) | Round half-up to £1 \[unverified rounding rule\] | 0.5 boundary |
| 6.4.5R–6.4.6R | Look-through, CEIFs separate | Holdings, investee cost ratios | Weighted look-through, CEIF split | FoF with a CEIF sleeve |
| 6.5.1R–6.5.2R | Explicit only, 36-month average | Trade-cost ledger, average net assets | Average and annualise, estimate if short | 20-month fund flagged as estimate |
| 7.1.1R | 10y or life, at most 60 days stale | NAV, launch date | Window | 4y fund gives 4y graph |
| 7.2.4R | £10,000, month-ends, net | NAV, distributions | Rebase, reinvest, resample | Month-end holiday, USD class starts at 10,000 USD |
| 7.5.1R | Mark material change | Change dates | Annotate | Marker present |
| 3.2.2R, 3.2.4R | Annual and event review | Review calendar, events | Recalculate | Boundary alone does not trigger (3.2.5G) |
| 3.5.2R–3.5.3R | CSV, free, with revision date and rationale | All outputs | Render | Columns match the schema. Rationale present when downgraded |

## 9. Open questions and verification

Eight questions change numbers in the library. Q1 to Q3 should be settled before the risk engine is frozen.

| # | Question | Rule | Proposed reading | What would confirm or contradict it |
| --- | --- | --- | --- | --- |
| Q1 | Does "volatility track record shorter than 5 years" count simulated or benchmark history? | 5.5.1R(6) vs 5.2.2R | Own history only, so a 3-year-old fund scores at least 9 | FCA Q&A or a supervisory statement. IA guidance. How vendors score young funds |
| Q2 | What is the £ value of the "applicable assumed investment amount"? | 6.2.1R, 6.3.1R, Glossary | Read the Glossary definition. Do not assume | FCA Glossary entry |
| Q3 | For a listed CEIF, is volatility on share price or NAV? | 5.2.1R, 5.2.3R, 5.5.1R(7) | Share price, being what the investor holds, with NAV smoothing considered under 5.6.1R | AIC guidance. Published CEIF product summaries |
| Q4 | Exact formula in 5.2.4R: divisor T−1 or T, log or simple returns? | 5.2.4R | Formula shown in section 5, simple returns | The Handbook image of 5.2.4R |
| Q5 | Does "net of costs" in the graph include entry and exit charges? | 7.2.4R(3) | No, NAV-to-NAV | COBS 4.6 realignment consultation. IA guidance |
| Q6 | Record keeping for the score: 5.6.8R or 5.7.3R? Sch 1 cites 5.7.3R, the rule text read was numbered 5.6.8R | 5.6.8R, Sch 1 | Possible numbering mismatch. 5 years either way | Current Handbook text |
| Q7 | How is the CEIF cost-to-NAV ratio weighted? | 6.4.6R, PS 4.12–4.15 | Holdings-weighted latest ratios | Full 6.4 text. AIC guidance |
| Q8 | Are 3 months at ≥50% illiquid consecutive within the last 12, measured at month-end? | 5.6.5R(b) | Yes, month-end snapshots | FCA Q&A. Depositary practice |

**What an independent reviewer should check.**

1. Every DISC reference against the live Handbook as at the review date, including the two image formulas (5.2.4R, 5.3.2R(4)) and the Q6 numbering.
2. The "Why" lines against the raw CP24/30 and CP25/9 response tables, not just the PS summaries used here.
3. The scope reasoning (section 1), which is still unverified.
4. Library numbers against a second, independent implementation on the same 2–3 real share classes. Agreement to within rounding at every band edge.
5. The CCI vs PRIIPs table against RTS Annexes VI Part 2, VII and VIII, which were not read.

**External sources to test the readings against.** FCA CCI Q&A or webpages, if published \[unverified that any exist\]. Investment Association guidance (funds, costs, past performance). AIC guidance (CEIFs, Q3, Q7). ABI (IBIPs). Structured products trade-body guidance (VeV). Vendor outputs, such as FE fundinfo, on the same ISINs. Law-firm briefings only to flag where they read a rule differently.

**Sources opened for this edition:** [SI 2024/1198](https://www.legislation.gov.uk/uksi/2024/1198) · [PS25/20 incl. FCA 2025/52](https://www.fca.org.uk/publication/policy/ps25-20.pdf) · [EU RTS 2017/653](https://eur-lex.europa.eu/eli/reg_del/2017/653/2023-01-01/eng).
