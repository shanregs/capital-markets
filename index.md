# Capital Markets — Self-Paced Learning Path — Index

Master index for all module files. See [`capital_markets_self_paced_learning_path.md`](./docs/1-capital-markets/capital_markets_self_paced_learning_path.md) for the full original curriculum (all 14 modules, study method, and priorities) in one document. As each module gets its own expanded write-up (with extra examples, numbers, actor tables, and diagrams), it's linked below.

Modules 4–9 form the **Asset Class Roadmap** — Equity, Fixed Income, FX, Commodities, Rates, and Credit, each studied one at a time through the same eight-part pattern (What is it → Products → Security vs. Contract → Real trade example → Trade lifecycle → Identifiers → Exchange vs OTC/Bilateral/Cleared → Regulatory perspective). **Module 15 (Listed Derivatives)** sits apart from that roadmap — it's cross-cutting (Futures &amp; Listed Options on any of the six asset classes' underlyings), matching the work data model taxonomy's own "7. Listed Derivatives" node.

Example bank used throughout every module: **Bank Of Toronto** (fictional, for illustration only).

Also see: [**Abbreviations Glossary**](./docs/1-capital-markets/abbreviations.md) ([HTML](./docs/1-capital-markets/abbreviations.html)) — every acronym used across the modules and worked examples (234 in all) in one lookup reference, in 15 sections: (1) Identifiers, (2) Market Structure, (3) Products & Derivatives, (4) Rates & Benchmarks, (5) Pricing & Valuation, (6) Settlement & Clearing, (7) Risk & Margin, (8) Global Regulatory Bodies, (9) Regional Regimes, (10) Organizational, (11) Exchanges & Infrastructure, (12) More Regulators & Bodies, (13) Reporting Terms & Codes (incl. SFTR/EMIR action-type codes), (14) Currencies, Products & Valuation, (15) Systems & Technology. Every module and worked example also ends with an "Abbreviations Used" table expanding the acronyms that appear in it. Spoken-Tamil version: [Abbreviations-Glossary-Tamil](./tamil/Abbreviations-Glossary-Tamil.md).

Also see: [**Systems Landscape**](./docs/1-capital-markets/systems-landscape.md) ([HTML](./docs/1-capital-markets/systems-landscape.html)) — the actual Front/Middle/Back Office systems, data flows, and settlement cycles used in Canada, the US, the UK, and the EU, plus the regulatory bodies in each.

Modules 16–26 are **deep-dive/reference modules** — each expands one topic already touched on by Modules 1–15 into its own full write-up (theory, worked examples with real numbers, an actors cast, and a recap quiz), rather than adding a new asset class or lifecycle stage. See the Modules table below.

Also see: [**Basis Points Deep Dive**](./docs/1-capital-markets/module-24-basis-points-deep-dive.md) ([HTML](./docs/1-capital-markets/module-24-basis-points-deep-dive.html)) — what a basis point is, how it shows up (or deliberately doesn't) across Fixed Income, Rates, Credit, Equity and FX, how often it actually changes, and the DV01/Spread DV01 mechanism that ties bps moves directly to Valuation, MTM and YTM.

Also see: [**Position Deep Dive**](./docs/1-capital-markets/module-25-position-deep-dive.md) ([HTML](./docs/1-capital-markets/module-25-position-deep-dive.html)) — what a Position is (vs. a Trade), how it's built across Equity, Fixed Income, FX, Rates, Credit and Commodities, how often it actually changes, how it drives Valuation/MTM/YTM and VaR, and how EMIR/SFTR turn its daily revaluation into a standing regulatory reporting obligation.

Also see: [**Complete OTC Derivative Lifecycle — USD/CAD FX Forward**](./docs/1-capital-markets/module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md) ([HTML](./docs/1-capital-markets/module-26-otc-derivative-usd-cad-forward-complete-lifecycle.html)) — one Bank Of Toronto FX Forward taken through every operational stage at once (Trade Capture → Confirmation → Enrichment → Valuation → MTM → Collateral → Settlement → Regulatory Reporting), system by system and field by field, closing with a suggested microservices/event-driven architecture.

---

<!-- learning-path:start -->
## Recommended Learning Path

Read the modules in this order. It follows how the modules actually build on each other, so each step only relies on what came before it. The module numbers stay the same; two modules are read out of numeric order: **Module 15** (Listed Derivatives) right after Credit, and **Module 19** (IRS Deep Dive) with the other derivatives deep dives. Each module also ends with *Previous / Next* links that follow this path. Read each worked example straight after its module, and keep the [Abbreviations Glossary](./docs/1-capital-markets/abbreviations.md) open throughout.

### Phase 1 — Foundations

*The vocabulary, the hierarchy every trade sits in, and the nine-stage lifecycle every later module reuses.*

| Step | Module | Read alongside |
|---:|---|---|
| 1 | [Module 1 — Capital Markets Fundamentals](./docs/1-capital-markets/module-01-fundamentals.md) | — |
| 2 | [Module 2 — Asset Class → Product → Instrument → Trade](./docs/1-capital-markets/module-02-hierarchy.md) | — |
| 3 | [Module 3 — Trade Lifecycle](./docs/1-capital-markets/module-03-trade-lifecycle.md) | — |

### Phase 2 — Asset Classes, One at a Time

*Each asset class through the same eight-part pattern, then Listed Derivatives, which builds on all six.*

| Step | Module | Read alongside |
|---:|---|---|
| 4 | [Module 4 — Equity](./docs/1-capital-markets/module-04-equity.md) | [Cash Equity Trade](./examples/Cash_Equity_Trade_Complete_Example.md) |
| 5 | [Module 5 — Fixed Income](./docs/1-capital-markets/module-05-fixed-income.md) | [Fixed Income Bond](./examples/Fixed_Income_Bond_Complete_Example.md), [Repo / SFT](./examples/Repo_Securities_Financing_Complete_Example.md) |
| 6 | [Module 6 — FX](./docs/1-capital-markets/module-06-fx.md) | [FX Spot](./examples/FX_Spot_Complete_Example.md), [FX Forward](./examples/FX_Forward_Complete_Example.md), [FX Option](./examples/FX_Option_Complete_USDCAD_Example.md) |
| 7 | [Module 7 — Commodities](./docs/1-capital-markets/module-07-commodities.md) | [Physical Commodity](./examples/Commodity_Physical_Complete_Example.md), [Commodity Swap](./examples/Commodity_Swap_Complete_Example.md) |
| 8 | [Module 8 — Rates](./docs/1-capital-markets/module-08-rates.md) | [IRS](./examples/Interest_Rate_Swap_IRS_Complete_Example.md), [FRA](./examples/FRA_Forward_Rate_Agreement_Complete_Example.md), [Cap](./examples/Interest_Rate_Cap_Complete_Example.md), [Floor](./examples/Interest_Rate_Floor_Complete_Example.md), [Collar](./examples/Interest_Rate_Collar_Complete_Example.md), [Swaption](./examples/Swaption_Complete_Example.md), [Cross-Currency Swap](./examples/Cross_Currency_Swap_Complete_Example.md) |
| 9 | [Module 9 — Credit](./docs/1-capital-markets/module-09-credit.md) | [CDS](./examples/Credit_Default_Swap_CDS_Complete_Example.md) |
| 10 | [Module 15 — Listed Derivatives](./docs/1-capital-markets/module-15-listed-derivatives.md) *(moved up: builds on Modules 4–9, and Modules 10–12 already use it)* | [Listed Futures & Options](./examples/Listed_Futures_and_Options_Complete_Example.md) |

### Phase 3 — After the Trade: Valuation, Risk, Collateral & Parties

*What a trade is worth, the exposure it creates, the collateral that covers it, and who every party is.*

| Step | Module | Read alongside |
|---:|---|---|
| 11 | [Module 10 — Valuation](./docs/1-capital-markets/module-10-valuation.md) | — |
| 12 | [Module 11 — Risk & Exposure](./docs/1-capital-markets/module-11-risk-exposure.md) | — |
| 13 | [Module 12 — Collateral & Margin](./docs/1-capital-markets/module-12-collateral-margin.md) | — |
| 14 | [Module 13 — Parties, LEIs & Market Infrastructure](./docs/1-capital-markets/module-13-parties-leis.md) | [Systems Landscape](./docs/1-capital-markets/systems-landscape.md) |

### Phase 4 — Regulatory Reporting

*The reporting obligations, then one deep dive per regime and identifier standard.*

| Step | Module | Read alongside |
|---:|---|---|
| 15 | [Module 14 — Regulatory Reporting + IT View](./docs/2-reporting/module-14-regulatory-reporting.md) | — |
| 16 | [Module 16 — SFTR Reporting Deep Dive](./docs/2-reporting/module-16-sftr-reporting.md) | — |
| 17 | [Module 17 — UK DMO Reporting Deep Dive](./docs/2-reporting/module-17-dmo-uk-reporting.md) | — |
| 18 | [Module 18 — UPI, UTI & ANNA-DSB Deep Dive](./docs/2-reporting/module-18-upi-uti-dsb-deep-dive.md) | — |
| 19 | [Module 20 — MiFID II / MiFIR Reporting Deep Dive](./docs/2-reporting/module-20-mifid-reporting.md) | — |
| 20 | [Module 21 — ISDA Product Taxonomy Deep Dive](./docs/2-reporting/module-21-isda-product-taxonomy-deep-dive.md) | — |

### Phase 5 — Derivatives & Cross-Cutting Deep Dives

*Full write-ups of topics the earlier modules introduced: IRS, hedging, the three OTC building blocks, basis points and positions.*

| Step | Module | Read alongside |
|---:|---|---|
| 21 | [Module 19 — Interest Rate Swap (IRS) Deep Dive](./docs/1-capital-markets/module-19-interest-rate-swap-deep-dive.md) *(moved here from the reporting group: extends Module 8)* | — |
| 22 | [Module 22 — Hedging Deep Dive](./docs/1-capital-markets/module-22-hedging-deep-dive.md) | — |
| 23 | [Module 23 — Forward, Swap & Option Deep Dive](./docs/1-capital-markets/module-23-otc-forward-swap-option-deep-dive.md) | [Equity Total Return Swap](./examples/Equity_Total_Return_Swap_Complete_Example.md) |
| 24 | [Module 24 — Basis Points Deep Dive](./docs/1-capital-markets/module-24-basis-points-deep-dive.md) | — |
| 25 | [Module 25 — Position Deep Dive](./docs/1-capital-markets/module-25-position-deep-dive.md) | — |

### Phase 6 — Capstone

*One OTC trade taken through every stage, tying the whole path together.*

| Step | Module | Read alongside |
|---:|---|---|
| 26 | [Module 26 — Complete OTC Derivative Lifecycle — USD/CAD FX Forward](./docs/1-capital-markets/module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md) | — |

<!-- learning-path:end -->

---

## Modules

| # | Title | Priority | Status | Markdown | HTML |
|---:|---|---|---|---|---|
| 1 | Capital Markets Fundamentals | Standard | ✅ Available | [module-01-fundamentals.md](./docs/1-capital-markets/module-01-fundamentals.md) | [module-01-fundamentals.html](./docs/1-capital-markets/module-01-fundamentals.html) |
| 2 | Asset Class → Product → Instrument → Trade | 🔺 High | ✅ Available | [module-02-hierarchy.md](./docs/1-capital-markets/module-02-hierarchy.md) | [module-02-hierarchy.html](./docs/1-capital-markets/module-02-hierarchy.html) |
| 3 | Trade Lifecycle | 🔺 High (20%) | ✅ Available | [module-03-trade-lifecycle.md](./docs/1-capital-markets/module-03-trade-lifecycle.md) | [module-03-trade-lifecycle.html](./docs/1-capital-markets/module-03-trade-lifecycle.html) |
| 4 | **Equity** *(Asset Class Roadmap 1/6)* | Standard | ✅ Available | [module-04-equity.md](./docs/1-capital-markets/module-04-equity.md) | [module-04-equity.html](./docs/1-capital-markets/module-04-equity.html) |
| 5 | **Fixed Income** *(Asset Class Roadmap 2/6)* | 🔺 High (20%) | ✅ Available | [module-05-fixed-income.md](./docs/1-capital-markets/module-05-fixed-income.md) | [module-05-fixed-income.html](./docs/1-capital-markets/module-05-fixed-income.html) |
| 6 | **FX** *(Asset Class Roadmap 3/6)* | Standard | ✅ Available | [module-06-fx.md](./docs/1-capital-markets/module-06-fx.md) | [module-06-fx.html](./docs/1-capital-markets/module-06-fx.html) |
| 7 | **Commodities** *(Asset Class Roadmap 4/6)* | Standard | ✅ Available | [module-07-commodities.md](./docs/1-capital-markets/module-07-commodities.md) | [module-07-commodities.html](./docs/1-capital-markets/module-07-commodities.html) |
| 8 | **Rates** *(Asset Class Roadmap 5/6)* | 🔺 High (20%) | ✅ Available | [module-08-rates.md](./docs/1-capital-markets/module-08-rates.md) | [module-08-rates.html](./docs/1-capital-markets/module-08-rates.html) |
| 9 | **Credit** *(Asset Class Roadmap 6/6)* | 🔺 High (20%) | ✅ Available | [module-09-credit.md](./docs/1-capital-markets/module-09-credit.md) | [module-09-credit.html](./docs/1-capital-markets/module-09-credit.html) |
| 10 | Valuation | 🔺 Highest | ✅ Available | [module-10-valuation.md](./docs/1-capital-markets/module-10-valuation.md) | [module-10-valuation.html](./docs/1-capital-markets/module-10-valuation.html) |
| 11 | Risk & Exposure | 🔺 High (20%) | ✅ Available | [module-11-risk-exposure.md](./docs/1-capital-markets/module-11-risk-exposure.md) | [module-11-risk-exposure.html](./docs/1-capital-markets/module-11-risk-exposure.html) |
| 12 | Collateral & Margin | 🔺 Major focus (20%) | ✅ Available | [module-12-collateral-margin.md](./docs/1-capital-markets/module-12-collateral-margin.md) | [module-12-collateral-margin.html](./docs/1-capital-markets/module-12-collateral-margin.html) |
| 13 | Parties, LEIs & Market Infrastructure | Standard (10%) | ✅ Available | [module-13-parties-leis.md](./docs/1-capital-markets/module-13-parties-leis.md) | [module-13-parties-leis.html](./docs/1-capital-markets/module-13-parties-leis.html) |
| 14 | Regulatory Reporting + IT View | Standard | ✅ Available | [module-14-regulatory-reporting.md](./docs/2-reporting/module-14-regulatory-reporting.md) | [module-14-regulatory-reporting.html](./docs/2-reporting/module-14-regulatory-reporting.html) |
| 15 | **Listed Derivatives** *(cross-cutting — not part of the 6-asset-class roadmap)* | Standard | ✅ Available | [module-15-listed-derivatives.md](./docs/1-capital-markets/module-15-listed-derivatives.md) | [module-15-listed-derivatives.html](./docs/1-capital-markets/module-15-listed-derivatives.html) |
| 16 | **SFTR Reporting Deep Dive** *(reference — extends Module 5 §8 / Module 14)* | Reference | ✅ Available | [module-16-sftr-reporting.md](./docs/2-reporting/module-16-sftr-reporting.md) | [module-16-sftr-reporting.html](./docs/2-reporting/module-16-sftr-reporting.html) |
| 17 | **UK DMO Reporting Deep Dive** *(reference — extends Module 5 §8)* | Reference | ✅ Available | [module-17-dmo-uk-reporting.md](./docs/2-reporting/module-17-dmo-uk-reporting.md) | [module-17-dmo-uk-reporting.html](./docs/2-reporting/module-17-dmo-uk-reporting.html) |
| 18 | **UPI, UTI &amp; ANNA-DSB Deep Dive** *(reference — extends Module 2 §12)* | Reference | ✅ Available | [module-18-upi-uti-dsb-deep-dive.md](./docs/2-reporting/module-18-upi-uti-dsb-deep-dive.md) | [module-18-upi-uti-dsb-deep-dive.html](./docs/2-reporting/module-18-upi-uti-dsb-deep-dive.html) |
| 19 | **Interest Rate Swap (IRS) Deep Dive** *(reference — extends Module 8 §4a)* | Reference | ✅ Available | [module-19-interest-rate-swap-deep-dive.md](./docs/1-capital-markets/module-19-interest-rate-swap-deep-dive.md) | — |
| 20 | **MiFID II / MiFIR Reporting Deep Dive** *(reference — extends Module 4 §8)* | Reference | ✅ Available | [module-20-mifid-reporting.md](./docs/2-reporting/module-20-mifid-reporting.md) | [module-20-mifid-reporting.html](./docs/2-reporting/module-20-mifid-reporting.html) |
| 21 | **ISDA Product Taxonomy Deep Dive** *(reference — extends Module 2 §7–8)* | Reference | ✅ Available | [module-21-isda-product-taxonomy-deep-dive.md](./docs/2-reporting/module-21-isda-product-taxonomy-deep-dive.md) | [module-21-isda-product-taxonomy-deep-dive.html](./docs/2-reporting/module-21-isda-product-taxonomy-deep-dive.html) |
| 22 | **Hedging Deep Dive** *(reference — cross-cutting across all asset classes)* | Reference | ✅ Available | [module-22-hedging-deep-dive.md](./docs/1-capital-markets/module-22-hedging-deep-dive.md) | [module-22-hedging-deep-dive.html](./docs/1-capital-markets/module-22-hedging-deep-dive.html) |
| 23 | **Forward, Swap &amp; Option Deep Dive** *(reference — cross-cutting across all asset classes)* | Reference | ✅ Available | [module-23-otc-forward-swap-option-deep-dive.md](./docs/1-capital-markets/module-23-otc-forward-swap-option-deep-dive.md) | [module-23-otc-forward-swap-option-deep-dive.html](./docs/1-capital-markets/module-23-otc-forward-swap-option-deep-dive.html) |
| 24 | **Basis Points Deep Dive** *(reference — cross-cutting across all asset classes; extends Module 5 §1, Module 8 §1, Module 9, Module 10 §3–4)* | Reference | ✅ Available | [module-24-basis-points-deep-dive.md](./docs/1-capital-markets/module-24-basis-points-deep-dive.md) | [module-24-basis-points-deep-dive.html](./docs/1-capital-markets/module-24-basis-points-deep-dive.html) |
| 25 | **Position Deep Dive** *(reference — cross-cutting across all asset classes; extends Module 3 §1, Modules 4–9 §5, Module 10, Module 11 §6, Module 14 §1)* | Reference | ✅ Available | [module-25-position-deep-dive.md](./docs/1-capital-markets/module-25-position-deep-dive.md) | [module-25-position-deep-dive.html](./docs/1-capital-markets/module-25-position-deep-dive.html) |
| 26 | **Complete OTC Derivative Lifecycle — USD/CAD FX Forward** *(reference — full end-to-end architecture walkthrough)* | Reference | ✅ Available | [module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md](./docs/1-capital-markets/module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md) | [module-26-otc-derivative-usd-cad-forward-complete-lifecycle.html](./docs/1-capital-markets/module-26-otc-derivative-usd-cad-forward-complete-lifecycle.html) |

Priority column reflects the weighting in the "Priority for My Current Work" table of the original curriculum doc; Modules 16–26 are outside that original weighting (marked **Reference**) since they were added afterward as deep dives into topics the first 15 modules already introduced. Modules 4–9 (the Asset Class Roadmap) are built **one at a time, in order** — Equity first. **The full 14-module path, plus the cross-cutting Module 15 (Listed Derivatives), is complete**, and Modules 16–26 layer additional depth on top of it. Module 14 closes the core path's loop by fully annotating the curriculum's own capstone `IRS12345` trade record field-by-field against everything built in Modules 1–13 and 15 — see the curriculum doc's own "Final End-to-End Case Study" to test it cold.

---

## Reference

| Resource | Markdown | HTML |
|---|---|---|
| Abbreviations Glossary — identifiers, market structure, products, rates, valuation, settlement, risk, regulation, plus exchanges &amp; infrastructure, more regulators &amp; bodies, reporting terms &amp; codes, currencies &amp; products, systems &amp; technology (15 sections) | [abbreviations.md](./docs/1-capital-markets/abbreviations.md) | [abbreviations.html](./docs/1-capital-markets/abbreviations.html) |
| Systems Landscape — Front/Middle/Back Office systems, data flows &amp; settlement cycles in Canada, US, UK &amp; EU, plus regulators | [systems-landscape.md](./docs/1-capital-markets/systems-landscape.md) | [systems-landscape.html](./docs/1-capital-markets/systems-landscape.html) |
| Tamil Notes — standalone Tamil-language study notes (Equity, Interest Rate Swap), not part of the numbered curriculum | [tamil/index.md](./tamil/index.md) | [tamil/index.html](./tamil/index.html) |

These stay outside the module numbering by design — the first two are cross-cutting lookup material meant to be consulted alongside *any* module (see Modules 16–24 above for those); the Tamil notes are a separate, Tamil-language pass over the same concepts.

---

## Complete Worked Examples

Standalone, numbers-first worked examples under [`examples/`](./examples/) — each one walks a single trade end-to-end (Business Scenario → Trade Economics → worked numeric scenarios → Valuation/MTM → Trade Lifecycle → Trade Capture → Confirmation → Regulatory Reporting → a comparison table against the nearest related product). These sit alongside the Modules table above rather than replacing it — each links back to the module(s) that introduce the underlying concept.

### Cash Instruments

| Example | Relates to | Markdown | HTML |
|---|---|---|---|
| Cash Equity Trade | [Module 4 — Equity](./docs/1-capital-markets/module-04-equity.md) | [Cash_Equity_Trade_Complete_Example.md](./examples/Cash_Equity_Trade_Complete_Example.md) | [HTML](./examples/Cash_Equity_Trade_Complete_Example.html) |
| Fixed Income Bond Trade | [Module 5 — Fixed Income](./docs/1-capital-markets/module-05-fixed-income.md) | [Fixed_Income_Bond_Complete_Example.md](./examples/Fixed_Income_Bond_Complete_Example.md) | [HTML](./examples/Fixed_Income_Bond_Complete_Example.html) |
| FX Spot Trade | [Module 6 — FX](./docs/1-capital-markets/module-06-fx.md) | [FX_Spot_Complete_Example.md](./examples/FX_Spot_Complete_Example.md) | [HTML](./examples/FX_Spot_Complete_Example.html) |
| Physical Commodity Trade | [Module 7 — Commodities](./docs/1-capital-markets/module-07-commodities.md) | [Commodity_Physical_Complete_Example.md](./examples/Commodity_Physical_Complete_Example.md) | [HTML](./examples/Commodity_Physical_Complete_Example.html) |

### Securities Financing (SFT)

| Example | Relates to | Markdown | HTML |
|---|---|---|---|
| Repo / Securities Financing Transaction | [Module 5 §8](./docs/1-capital-markets/module-05-fixed-income.md), [Module 16 — SFTR](./docs/2-reporting/module-16-sftr-reporting.md) | [Repo_Securities_Financing_Complete_Example.md](./examples/Repo_Securities_Financing_Complete_Example.md) | [HTML](./examples/Repo_Securities_Financing_Complete_Example.html) |

### OTC Derivatives — Rates Chain (FRA → CDS)

Reads best in order — each lesson links to the next: **FRA → Cap → Floor → Collar → Swaption → Cross-Currency Swap → CDS**.

| Example | Relates to | Markdown | HTML |
|---|---|---|---|
| Interest Rate Swap (IRS) | [Module 8 — Rates](./docs/1-capital-markets/module-08-rates.md), [Module 19 — IRS Deep Dive](./docs/1-capital-markets/module-19-interest-rate-swap-deep-dive.md) | [Interest_Rate_Swap_IRS_Complete_Example.md](./examples/Interest_Rate_Swap_IRS_Complete_Example.md) | [HTML](./examples/Interest_Rate_Swap_IRS_Complete_Example.html) |
| FRA — Forward Rate Agreement | [Module 8 — Rates](./docs/1-capital-markets/module-08-rates.md) | [FRA_Forward_Rate_Agreement_Complete_Example.md](./examples/FRA_Forward_Rate_Agreement_Complete_Example.md) | [HTML](./examples/FRA_Forward_Rate_Agreement_Complete_Example.html) |
| Interest Rate Cap | [Module 8 — Rates](./docs/1-capital-markets/module-08-rates.md) | [Interest_Rate_Cap_Complete_Example.md](./examples/Interest_Rate_Cap_Complete_Example.md) | [HTML](./examples/Interest_Rate_Cap_Complete_Example.html) |
| Interest Rate Floor | [Module 8 — Rates](./docs/1-capital-markets/module-08-rates.md) | [Interest_Rate_Floor_Complete_Example.md](./examples/Interest_Rate_Floor_Complete_Example.md) | [HTML](./examples/Interest_Rate_Floor_Complete_Example.html) |
| Interest Rate Collar | [Module 8 — Rates](./docs/1-capital-markets/module-08-rates.md) | [Interest_Rate_Collar_Complete_Example.md](./examples/Interest_Rate_Collar_Complete_Example.md) | [HTML](./examples/Interest_Rate_Collar_Complete_Example.html) |
| Swaption | [Module 8 — Rates](./docs/1-capital-markets/module-08-rates.md) | [Swaption_Complete_Example.md](./examples/Swaption_Complete_Example.md) | [HTML](./examples/Swaption_Complete_Example.html) |
| Cross-Currency Swap | [Module 8 — Rates](./docs/1-capital-markets/module-08-rates.md), [Module 6 — FX](./docs/1-capital-markets/module-06-fx.md) | [Cross_Currency_Swap_Complete_Example.md](./examples/Cross_Currency_Swap_Complete_Example.md) | [HTML](./examples/Cross_Currency_Swap_Complete_Example.html) |
| Credit Default Swap (CDS) | [Module 9 — Credit](./docs/1-capital-markets/module-09-credit.md) | [Credit_Default_Swap_CDS_Complete_Example.md](./examples/Credit_Default_Swap_CDS_Complete_Example.md) | [HTML](./examples/Credit_Default_Swap_CDS_Complete_Example.html) |

### OTC Derivatives — Other Asset Classes

| Example | Relates to | Markdown | HTML |
|---|---|---|---|
| FX Forward | [Module 6 — FX](./docs/1-capital-markets/module-06-fx.md), [Module 2 §10](./docs/1-capital-markets/module-02-hierarchy.md), [Module 26](./docs/1-capital-markets/module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md) | [FX_Forward_Complete_Example.md](./examples/FX_Forward_Complete_Example.md) | [HTML](./examples/FX_Forward_Complete_Example.html) |
| FX Option | [Module 6 — FX](./docs/1-capital-markets/module-06-fx.md) | [FX_Option_Complete_USDCAD_Example.md](./examples/FX_Option_Complete_USDCAD_Example.md) | [HTML](./examples/FX_Option_Complete_USDCAD_Example.html) |
| Commodity Swap | [Module 7 — Commodities](./docs/1-capital-markets/module-07-commodities.md) | [Commodity_Swap_Complete_Example.md](./examples/Commodity_Swap_Complete_Example.md) | [HTML](./examples/Commodity_Swap_Complete_Example.html) |
| Equity Total Return Swap (TRS) | [Module 4 — Equity](./docs/1-capital-markets/module-04-equity.md), [Module 23](./docs/1-capital-markets/module-23-otc-forward-swap-option-deep-dive.md) | [Equity_Total_Return_Swap_Complete_Example.md](./examples/Equity_Total_Return_Swap_Complete_Example.md) | [HTML](./examples/Equity_Total_Return_Swap_Complete_Example.html) |

### Listed Derivatives

| Example | Relates to | Markdown | HTML |
|---|---|---|---|
| Listed Futures & Listed Options | [Module 15 — Listed Derivatives](./docs/1-capital-markets/module-15-listed-derivatives.md) | [Listed_Futures_and_Options_Complete_Example.md](./examples/Listed_Futures_and_Options_Complete_Example.md) | [HTML](./examples/Listed_Futures_and_Options_Complete_Example.html) |

Example bank used throughout: **Canada Bank of Toronto (CBT)** in the FRA→CDS rates chain and the FX Option example; **Bank Of Toronto** in every other example — both fictional, for illustration only.

---

## Conventions for every module

- Each module file follows: **Concept → Real trade example (with numbers) → Actors involved → ASCII flow diagram → Takeaway → Recap quiz.**
- Example bank is always **Bank Of Toronto** — never the real bank name.
- Each `.md` module has a matching `.html` version (same content, styled as a standalone page) once built.
- Update this table's **Status** and links as new modules are written.
