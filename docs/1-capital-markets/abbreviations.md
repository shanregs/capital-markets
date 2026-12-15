# Capital Markets — Abbreviations Glossary

[← Back to Index](../../index.md)

> Audience note: written for a software architect (Java background) new to Finance/Capital Markets.
> Companion reference to the module files — not a module itself. Use it as a lookup whenever an unfamiliar acronym shows up in a reporting field.

---

## 1. Instrument & Trade Identifiers

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **ISIN** | International Securities Identification Number | Global, 12-character identifier for a security (2-letter country code + 9-char body + check digit). See [Module 2](./module-02-hierarchy.md) §2. |
| **CUSIP** | Committee on Uniform Securities Identification Procedures | 9-character identifier for US/Canada securities; embedded inside the ISIN for North American securities. |
| **SEDOL** | Stock Exchange Daily Official List | 7-character UK-originated identifier, still used for some London-listed securities. |
| **UPI** | Unique Product Identifier | Global identifier for OTC derivative *products* (not individual trades) — increasingly replaces ad-hoc internal codes in regulatory reporting. See [Module 2](./module-02-hierarchy.md) §11. |
| **UTI** | Unique Trade Identifier | Globally unique identifier for one specific derivative *transaction*, generated at execution — the derivatives world's answer to a "Trade ID." |
| **CFI Code** | Classification of Financial Instruments (ISO 10962) | 6-character code on a security master describing instrument type (e.g. debt/equity, fixed/floating, voting rights). The cash-instrument counterpart to ISDA taxonomy for derivatives. See [Module 2](./module-02-hierarchy.md) §6. |
| **LEI** | Legal Entity Identifier | 20-character global identifier for a *legal entity* (a bank, fund, corporate) — not an instrument. Mandatory on most regulatory trade reports to identify counterparties. Covered in [Module 13](./module-13-parties-leis.md). On a Credit Default Swap specifically, LEI also identifies the *Reference Entity* — a second, distinct role beyond identifying counterparties ([Module 9](./module-09-credit.md) §6). |
| **MIC** | Market Identifier Code (ISO 10383) | 4-character code identifying a specific exchange or trading venue (e.g. `XNYS` for NYSE). |

---

## 2. Market Structure & Venues

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **OTC** | Over-the-Counter | A trade negotiated bilaterally between two parties, with no central exchange. See [Module 1](./module-01-fundamentals.md) §5. |
| **CCP** | Central Counterparty | A clearing house that steps in between two counterparties post-trade, becoming buyer to every seller and seller to every buyer, to reduce counterparty risk. Novation mechanics covered in [Module 3](./module-03-trade-lifecycle.md) §6; risk-reduction effect covered in [Module 11](./module-11-risk-exposure.md). For a Listed Derivative, novation happens instantaneously at execution rather than as a later step ([Module 7](./module-07-commodities.md) §5, [Module 15](./module-15-listed-derivatives.md) §1). |
| **LCH / SwapClear** | London Clearing House / SwapClear | LCH is a CCP group headquartered in London, part of the London Stock Exchange Group (LSEG) — one of the world's largest clearing houses. **SwapClear** is LCH's specific clearing service for interest rate swaps, novating the majority of the world's centrally-cleared IRS volume; "LCH" names the legal entity/group, "SwapClear" the product line within it. Used throughout this roadmap as the concrete, named CCP example. See [Module 3](./module-03-trade-lifecycle.md) §6, [Module 8](./module-08-rates.md) §7-9, [Systems Landscape](./systems-landscape.md) §6, §11. |
| **CSD** | Central Securities Depository | The single central ledger for a market recording ultimate legal ownership of securities (e.g. CDS in Canada, DTC in the US). See [Module 1](./module-01-fundamentals.md) §7. |
| **ICSD** | International Central Securities Depository | A CSD that settles cross-border/international securities (Euroclear, Clearstream). |
| **MTF** | Multilateral Trading Facility | A EU-regulated trading venue that isn't a formal "exchange" but still matches multiple buyers/sellers under common rules. |
| **SEF** | Swap Execution Facility | A US-regulated electronic venue for trading certain standardized OTC swaps, mandated post-2008 crisis to bring transparency to derivatives trading. |
| **SI** | Systematic Internalizer | A firm that deals on its own account when executing client orders outside a regulated exchange/MTF, above certain volume thresholds (an EU/MiFID II concept). |

---

## 3. Products & Derivatives

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **IRS** | Interest Rate Swap | Two parties exchange fixed vs floating interest cash flows on a notional. See [Module 1](./module-01-fundamentals.md) §8, [Module 2](./module-02-hierarchy.md) §8. |
| **FRA** | Forward Rate Agreement | A contract locking in an interest rate for a single future period — essentially a one-period IRS. |
| **CDS** | Credit Default Swap | Protection against a reference entity's default; buyer pays premium, seller pays out on a credit event. See [Module 2](./module-02-hierarchy.md) §9. |
| **TRS** | Total Return Swap | One party pays the total return (price change + income) of an asset in exchange for a funding-rate payment from the other. |
| **NDF** | Non-Deliverable Forward | An FX Forward where only the net cash difference settles (used when a currency isn't freely convertible) rather than both currencies physically exchanging. See [Module 2](./module-02-hierarchy.md) §10. |
| **ETD** | Exchange-Traded Derivative | A derivative (future, listed option) traded on a regulated exchange, contrasted with OTC. |
| **ETF** | Exchange-Traded Fund | A fund whose units trade on an exchange like a share, typically tracking an index. |
| **MBS** | Mortgage-Backed Security | A security backed by a pool of mortgage loans; principal amortizes over time. See [Module 2](./module-02-hierarchy.md) §6. |
| **ABS** | Asset-Backed Security | A security backed by a pool of non-mortgage assets (auto loans, credit card receivables, etc.). |
| **CLO** | Collateralized Loan Obligation | A securitization backed by a pool of leveraged corporate loans. |
| **CDO** | Collateralized Debt Obligation | A broader securitization structure backed by a pool of debt instruments, tranched by risk/seniority. |
| **ADR / GDR** | American / Global Depositary Receipt | A certificate representing shares of a foreign company, traded on a domestic exchange (e.g. a European company's shares traded in the US as an ADR). |
| **CTD** | Cheapest to Deliver | On a physically-settled bond future, the specific eligible bond (from a defined delivery basket) that's most economical for the short to source and deliver, chosen by the short using a published conversion factor. See [Module 15](./module-15-listed-derivatives.md) §5. |

---

## 4. Rates & Benchmarks

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **CORRA** | Canadian Overnight Repo Rate Average | Canada's risk-free overnight benchmark rate, calculated daily by the **Bank of Canada** from actual overnight repo transactions collateralized by Government of Canada securities — not from bank estimates the way CDOR/LIBOR were. Used as the floating leg on CAD swaps (see [Module 1](./module-01-fundamentals.md) §8's Underlier explainer and worked example; full CDOR-to-CORRA transition story in [Module 8](./module-08-rates.md) §1). |
| **CDOR** | Canadian Dollar Offered Rate | The legacy, survey-based CAD interbank benchmark CORRA replaced — banks self-reported what they believed they could borrow at, rather than CORRA's actual-transaction basis. **Discontinued after June 2024.** See [Module 8](./module-08-rates.md) §1. |
| **SOFR** | Secured Overnight Financing Rate | The US's risk-free overnight benchmark rate, successor to USD LIBOR. |
| **SONIA** | Sterling Overnight Index Average | The UK's risk-free overnight benchmark rate, successor to GBP LIBOR. |
| **LIBOR** | London Interbank Offered Rate | The legacy interbank benchmark rate, phased out by 2023 in favor of SOFR/SONIA/CORRA-style "risk-free rates." Still seen in legacy trade data. |
| **OIS** | Overnight Index Swap | A swap referencing a compounded overnight rate (like CORRA/SOFR) as its floating leg — now the standard IRS structure. |
| **bps** | Basis Points | 1 bps = 0.01% (one hundredth of a percent). Used to quote spreads, rates, and small price moves precisely (e.g. CDS spread "120 bps" in [Module 2](./module-02-hierarchy.md) §9). Full theory, cross-asset-class worked examples, and how bps drive Valuation/MTM/YTM: [Module 24 — Basis Points Deep Dive](./module-24-basis-points-deep-dive.md). |

---

## 5. Pricing & Valuation

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **YTM** | Yield to Maturity | The total annualized return on a bond if held to maturity, factoring in price paid, coupons, and the pull-to-par gain/loss. See [Module 1](./module-01-fundamentals.md) §1. |
| **MTM** | Mark-to-Market | Revaluing a position at current market prices/rates rather than its original trade price — what Middle Office computes daily. See [Module 1](./module-01-fundamentals.md) §4. |
| **Position** | (not an acronym) | The net, cumulative holding in an instrument at a point in time, built from every trade executed so far — a state that persists and revalues daily, distinct from a Trade (a one-time event). Full theory, cross-asset-class worked examples, and daily regulatory reporting impact: [Module 25 — Position Deep Dive](./module-25-position-deep-dive.md). |
| **NPV** | Net Present Value | The value today of a stream of future cash flows, discounted back at an appropriate rate. Full treatment in [Module 10](./module-10-valuation.md) (Valuation); [Module 8](./module-08-rates.md) (Rates) already uses NPV-style discounting for the FRA worked example's upfront settlement ([Module 8](./module-08-rates.md) §4b). |
| **PV01 / DV01** | Price/Dollar Value of 1 Basis Point | How much a position's value changes for a 1 bps move in interest rates — a core interest rate risk sensitivity measure, first previewed in [Module 5](./module-05-fixed-income.md) §1 (bond Duration) and [Module 8](./module-08-rates.md) §1 (Rates), fully covered in [Module 10](./module-10-valuation.md). The Credit-market equivalent for a spread move is "Spread DV01" / "CS01" — see [Module 24 — Basis Points Deep Dive](./module-24-basis-points-deep-dive.md) §5. |
| **P&L** | Profit and Loss | The gain or loss on a position or trade over a period. |
| **NAV** | Net Asset Value | The per-unit value of a fund's holdings (assets minus liabilities), used to price fund units/ETF shares. |
| **IPV** | Independent Price Verification | The control process (typically Product Control, inside Middle Office) that independently re-derives a position's valuation to check it against the Front Office's own mark — scrutiny intensity scales with Fair Value Level ([Module 10](./module-10-valuation.md) §6-7). |

---

## 6. Settlement & Clearing

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **T, T+1, T+2** | Trade Date, Trade Date + n business days | Standard settlement-timing shorthand. See [Module 1](./module-01-fundamentals.md) §6 for full worked examples with real dates. |
| **DvP** | Delivery versus Payment | A settlement mechanism ensuring securities and cash move simultaneously, so neither party is left exposed holding only one leg. See [Module 1](./module-01-fundamentals.md) §7. |
| **SSI** | Standard Settlement Instructions | Pre-agreed, static instructions (custodian, account number, etc.) telling counterparties where to deliver securities/cash for a given party — reference data, not per-trade data. |
| **FOP** | Free of Payment | A securities transfer with no corresponding cash payment (the opposite of DvP) — e.g. moving collateral, or a gift/internal transfer. |

---

## 7. Risk, Collateral & Margin

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **IM** | Initial Margin | Collateral posted upfront to cover potential future losses on a derivative position before it's even marked-to-market. Covered in [Module 12](./module-12-collateral-margin.md). |
| **VM** | Variation Margin | Collateral exchanged periodically (daily, for exchange-traded and many centrally-cleared products) to cover the *current* mark-to-market gain/loss on a position. Covered in [Module 12](./module-12-collateral-margin.md); concrete daily examples already worked in [Module 4](./module-04-equity.md) §4c, [Module 7](./module-07-commodities.md) §5, [Module 8](./module-08-rates.md) §5, and [Module 15](./module-15-listed-derivatives.md) §4c. |
| **CSA** | Credit Support Annex | The legal document (an annex to the ISDA Master Agreement) that sets out collateral terms between two OTC derivative counterparties. See [Module 2](./module-02-hierarchy.md) §7, [Module 12](./module-12-collateral-margin.md). |
| **VaR** | Value at Risk | A statistical estimate of the maximum expected loss on a portfolio over a given time horizon at a given confidence level. Covered in [Module 11](./module-11-risk-exposure.md). |
| **PFE** | Potential Future Exposure | An estimate of how large counterparty credit exposure on a derivative could grow over its remaining life. Covered in [Module 11](./module-11-risk-exposure.md). |
| **CVA** | Credit Valuation Adjustment | An adjustment to a derivative's value reflecting the risk that the counterparty might default before the contract matures — a direct application of Credit's default-risk mechanics ([Module 9](./module-09-credit.md)) to Risk & Exposure ([Module 11](./module-11-risk-exposure.md)). |
| **CE** | Current Exposure | The loss a firm would suffer TODAY if its counterparty defaulted right now — equal to MAX(MTM, 0), never negative. See [Module 11](./module-11-risk-exposure.md) §1. |
| **SA-CCR** | Standardized Approach for Counterparty Credit Risk | The current Basel methodology banks use to calculate regulatory capital against counterparty credit risk on derivatives, formalizing Current Exposure/PFE/netting into a regulator-mandated formula. See [Module 11](./module-11-risk-exposure.md) §8. |
| **SIMM** | ISDA Standard Initial Margin Model | ISDA's standardized model calculating Initial Margin for non-centrally-cleared derivatives directly from a position's risk sensitivities. See [Module 11](./module-11-risk-exposure.md) §7, [Module 12](./module-12-collateral-margin.md). |
| **UMR** | Uncleared Margin Rules | The joint IOSCO/BCBS framework requiring Initial and Variation Margin on non-centrally-cleared derivatives above certain thresholds. See [Module 11](./module-11-risk-exposure.md) §8, [Module 12](./module-12-collateral-margin.md). |
| **CCAR** | Comprehensive Capital Analysis and Review | The US Federal Reserve's annual stress-testing regime for large banks, extending VaR-style portfolio risk logic to extreme hypothetical macroeconomic scenarios. See [Module 11](./module-11-risk-exposure.md) §8. |
| **Haircut** | — (not an acronym, but standard shorthand) | A percentage reduction applied to a security's Market Value when used as collateral, converting it into Collateral Value. See [Module 12](./module-12-collateral-margin.md) §3. |
| **MTA** | Minimum Transfer Amount | The smallest collateral movement a CSA allows, alongside Threshold, to prevent constant tiny transfers as MTM wobbles day to day. See [Module 12](./module-12-collateral-margin.md) §5. |
| **AANA** | Average Aggregate Notional Amount | The metric that determines which phase of UMR's six-wave rollout a firm falls into — the largest-AANA dealers were brought into scope first. See [Module 12](./module-12-collateral-margin.md) §8. |
| **HQLA** | High-Quality Liquid Assets | The pool of assets a bank must hold enough of, under Basel's LCR, to survive a 30-day stress scenario — posting collateral ties up a bank's own HQLA. See [Module 12](./module-12-collateral-margin.md) §8. |
| **LCR** | Liquidity Coverage Ratio | The Basel III/IV ratio requiring a bank to hold enough HQLA to survive a 30-day liquidity stress scenario — directly connected to collateral management ([Module 12](./module-12-collateral-margin.md) §8). |
| **CSDR** | Central Securities Depositories Regulation | The EU regime setting settlement-discipline rules (mandatory buy-ins, cash penalties for fails) that apply to securities-collateral movements settling through EU CSDs. See [Module 12](./module-12-collateral-margin.md) §8. |

---

## 8. Global Regulatory & Industry Bodies

Bodies and standards that operate above/across individual jurisdictions — every regional regime in Section 9 ultimately traces back to one of these.

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **ISDA** | International Swaps and Derivatives Association | The trade body standardizing OTC derivative documentation (Master Agreement) and product classification (ISDA Taxonomy). See [Module 2](./module-02-hierarchy.md) §7. Its **Determinations Committees** — industry panels, not a government regulator — rule on whether a CDS Credit Event has occurred, the single most consequential decision in a CDS's lifecycle ([Module 9](./module-09-credit.md) §5, §8). |
| **BCBS** | Basel Committee on Banking Supervision | The global standard-setter for bank capital/liquidity rules (the "Basel" accords) — drives IM/VM and capital requirements. |
| **IOSCO** | International Organization of Securities Commissions | The global standard-setter coordinating securities regulators across jurisdictions — the body whose principles underpin most national trade-reporting regimes. |
| **FSB** | Financial Stability Board | The G20-mandated body monitoring global financial system risk; it was the FSB that mandated OTC derivative reforms (clearing, reporting, margining) globally after the 2008 crisis, which each region below then implemented locally. |
| **CPMI** | Committee on Payments and Market Infrastructures | The global standard-setter for payment, clearing, and settlement systems (works jointly with IOSCO on CCP/CSD standards). |
| **GLEIF** | Global Legal Entity Identifier Foundation | The body overseeing the global LEI system — accredits the Local Operating Units (LOUs) that actually issue LEIs to firms in each country. |
| **LOU** | Local Operating Unit | The national entity actually accredited by GLEIF to issue and renew LEIs — an LEI's ACTIVE/LAPSED status ([Module 13](./module-13-parties-leis.md) §7) is maintained at the LOU level. |
| **IASB** | International Accounting Standards Board | The global accounting standard-setter — issues **IFRS 13**, the standard defining Fair Value and its Level 1/2/3 hierarchy ([Module 10](./module-10-valuation.md) §6). The first standard-setter in this glossary that isn't a markets/derivatives regulator at all, but an accounting one. |
| **FASB** | Financial Accounting Standards Board | The US accounting standard-setter — issues **ASC 820**, the US GAAP equivalent of IFRS 13, with the same Level 1/2/3 Fair Value concept. See [Module 10](./module-10-valuation.md) §8. |
| **FRTB** | Fundamental Review of the Trading Book | The BCBS's post-2008 overhaul of how banks calculate regulatory capital against trading-book market risk — directly penalizes banks for holding positions with less-observable, harder-to-verify (Level 2/3) valuations. See [Module 10](./module-10-valuation.md) §8. |

---

## 9. Regional Reporting Regimes & Regulators — US / UK / EU / Canada / Hong Kong

Every OTC derivative trade Bank Of Toronto books has to be reported *somewhere* under local law — but "somewhere" means a different regulator, a different rulebook, and often a different Trade Repository depending on which jurisdiction the trade (or the counterparty) touches. This section is the region-by-region map of who those regulators are.

### 9a. United States

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **CFTC** | Commodity Futures Trading Commission | The primary US regulator for OTC derivatives (swaps) — sets swap data reporting, clearing, and SEF trading rules under Dodd-Frank. |
| **SEC** | Securities and Exchange Commission | The US regulator for securities markets (equities, bonds, exchanges) and for *security-based* swaps (e.g. single-name equity/credit swaps) under Reg SBSR. |
| **Dodd-Frank Act** | Dodd-Frank Wall Street Reform and Consumer Protection Act | The 2010 US law mandating OTC derivative clearing, reporting, and SEF trading, in response to the 2008 financial crisis — the US's version of what EMIR does in the EU. |
| **Reg SBSR** | Regulation Security-Based Swap Reporting | The SEC's reporting rulebook for security-based swaps (as distinct from the CFTC's rules for other swaps) — a US-specific split not seen in most other jurisdictions. |
| **SDR** | Swap Data Repository | The US term for a Trade Repository — where CFTC-regulated swap data must be reported. |
| **FINRA** | Financial Industry Regulatory Authority | The US self-regulatory body overseeing broker-dealers. |
| **TRACE** | Trade Reporting and Compliance Engine | FINRA's post-trade price transparency system for corporate/agency bonds — a cash-bond reporting regime, separate from derivatives reporting. |
| **CAT** | Consolidated Audit Trail | The SEC-mandated system capturing order and trade lifecycle data across all US equity and options markets, for market surveillance. |

### 9b. United Kingdom

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **FCA** | Financial Conduct Authority | The UK's primary markets/conduct regulator — supervises trade reporting, market conduct, and most firms' day-to-day compliance. |
| **PRA** | Prudential Regulation Authority | The Bank of England unit responsible for the prudential (capital/solvency) supervision of banks and large investment firms — the UK's Basel-implementer. |
| **BoE** | Bank of England | The UK's central bank; oversees CCPs and systemic financial infrastructure alongside the PRA. |
| **UK EMIR** | UK European Market Infrastructure Regulation | EU EMIR as "onshored" into UK law after Brexit (1 Jan 2021) — same core reporting/clearing obligations, now supervised by the FCA/BoE instead of ESMA. |
| **UK MiFIR** | UK Markets in Financial Instruments Regulation | The onshored UK version of EU MiFIR, governing UK transaction reporting and market transparency post-Brexit. |

### 9c. European Union

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **EMIR** | European Market Infrastructure Regulation | The EU regulation requiring OTC derivative trades to be reported to Trade Repositories and, for standardized products, centrally cleared. |
| **EMIR REFIT** | EMIR Regulatory Fitness and Performance Programme | The 2024 overhaul standardizing EMIR's reporting fields onto the ISO 20022 XML message format — a major IT migration event for derivatives reporting pipelines. See [Module 14](../2-reporting/module-14-regulatory-reporting.md) §8. |
| **ISO 20022** | (ISO messaging standard, not an initialism) | The structured XML financial-messaging standard EMIR REFIT (and increasingly other regimes) reports are formatted in, replacing older, less structured formats. See [Module 14](../2-reporting/module-14-regulatory-reporting.md) §8. |
| **MiFID II / MiFIR** | Markets in Financial Instruments Directive / Regulation | The EU's core rulebook for market structure, transparency, and transaction reporting across most financial instruments. |
| **RTS 22** | Regulatory Technical Standard 22 | The specific MiFIR technical standard governing Transaction Reporting field content (~65 fields) — distinct from, and narrower in destination than, EMIR's own field set. See [Module 14](../2-reporting/module-14-regulatory-reporting.md) §4. |
| **ESMA** | European Securities and Markets Authority | The EU-level body that writes the technical standards under EMIR/MiFIR and coordinates the national regulators (NCAs) below. |
| **NCA** | National Competent Authority | The generic term for each EU member state's own regulator (e.g. Germany's BaFin, France's AMF) — day-to-day supervision happens at NCA level, with ESMA setting the common rulebook. |
| **SFTR** | Securities Financing Transactions Regulation | The EU regime requiring reporting of repo, securities lending, and other securities financing transactions — a sibling regime to EMIR, covering a different product set. |
| **TR** | Trade Repository | The generic EU/global term for the central registry OTC derivative trades must be reported to ([Module 1](./module-01-fundamentals.md) §5) — the EU equivalent of a US "SDR." |

### 9d. Canada

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **CSA** *(regulatory)* | Canadian Securities Administrators | The umbrella council of Canada's provincial/territorial securities regulators (OSC, AMF, BCSC, etc.) that jointly writes harmonized rules, including OTC derivatives trade-reporting rules. **Not** the same CSA as Credit Support Annex (Section 7) — the abbreviation collides, so always read it from context. |
| **OSC** | Ontario Securities Commission | Canada's largest provincial securities regulator (Canada has no single national SEC-equivalent — regulation is provincial, coordinated via the CSA above). |
| **CIRO** | Canadian Investment Regulatory Organization | Canada's self-regulatory body for investment dealers and trading activity, formed in 2023 from the merger of IIROC and the MFDA. |
| **TR Rules** | Trade Reporting Rules (e.g. Multilateral Instrument 96-101) | The CSA's harmonized OTC derivatives trade-reporting rules, requiring reporting to a designated Trade Repository — Canada's equivalent of EMIR/Dodd-Frank reporting. |
| **OSFI** | Office of the Superintendent of Financial Institutions | Canada's federal prudential regulator for banks and insurers — the Basel-implementer for Canadian banks like Bank Of Toronto. |
| **BoC** | Bank of Canada | Canada's central bank; publishes CORRA (Section 4) and oversees systemically important clearing/settlement systems. |

### 9e. Hong Kong

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **SFC** | Securities and Futures Commission | Hong Kong's primary securities and derivatives markets regulator. |
| **HKMA** | Hong Kong Monetary Authority | Hong Kong's central banking institution — jointly administers the OTC derivatives reporting regime with the SFC (for banks and licensed corporations respectively) and oversees systemic infrastructure. |
| **SFO** | Securities and Futures Ordinance | The primary Hong Kong statute under which the OTC derivatives reporting, clearing, and licensing regime is established. |
| **HKTR** | Hong Kong Trade Repository | The trade repository operated by the HKMA where OTC derivative transactions booked in/through Hong Kong must be reported. |

**Takeaway:** the pattern repeats everywhere even though the acronyms don't — every region has (1) a markets/conduct regulator, (2) a prudential/central-bank-linked supervisor, (3) a specific law or rulebook mandating OTC derivative reporting, and (4) a Trade Repository the data actually lands in. Once you can name those four things for one jurisdiction, spotting the equivalent in another is mostly a vocabulary exercise — the underlying reporting obligation ([Module 14](../2-reporting/module-14-regulatory-reporting.md)) is structurally the same everywhere.

---

## 10. Organizational Shorthand

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **FO / MO / BO** | Front Office / Middle Office / Back Office | The three-stage internal pipeline a trade passes through — execution, risk/valuation/confirmation, then settlement/reporting. See [Module 1](./module-01-fundamentals.md) §4. |
| **KYC** | Know Your Customer | The due-diligence process for verifying a counterparty's identity before trading with them — feeds into LEI/reference-data setup. |
| **AML** | Anti-Money Laundering | Regulatory controls preventing the financial system from being used to launder illicit funds. |

---

## 11. Exchanges, Clearing Houses & Market Infrastructure

> Named exchanges, CCPs, CSDs, payment systems and trade repositories that the modules use as concrete examples.

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **APA** | Approved Publication Arrangement | MiFIR entity that publishes post-trade transparency (price/volume) for OTC trades on the firm's behalf. See [Module 20](../2-reporting/module-20-mifid-reporting.md). |
| **ATS** | Alternative Trading System | A non-exchange trading venue (in Canada: Nasdaq CXC/CX2, Omega ATS) that matches orders under securities-regulator oversight; the North American cousin of an EU MTF. See [Module 4](./module-04-equity.md). |
| **CDCC** | Canadian Derivatives Clearing Corporation | TMX Group's CCP for Montréal Exchange futures/options and Canadian repo — Canada's equivalent of OCC/CME Clearing. See [Module 3](./module-03-trade-lifecycle.md), [Module 4](./module-04-equity.md), [Module 5](./module-05-fixed-income.md). |
| **CDSX** | CDS Clearing and Depository Services' settlement system | Canada's securities settlement system operated by CDS (TMX Group), where Canadian equity and bond trades settle DvP. See [Module 3](./module-03-trade-lifecycle.md), [Module 4](./module-04-equity.md), [Module 5](./module-05-fixed-income.md). |
| **CHAPS** | Clearing House Automated Payment System | The UK's high-value sterling RTGS payment system, operated by the Bank of England. See [Module 15](./module-15-listed-derivatives.md), [Systems Landscape](./systems-landscape.md). |
| **CLS** | Continuous Linked Settlement | FX settlement system that settles both currency legs simultaneously (PvP), eliminating FX settlement (Herstatt) risk; not a CCP. See [Module 3](./module-03-trade-lifecycle.md), [Module 6](./module-06-fx.md). |
| **CME** | Chicago Mercantile Exchange (CME Group) | The world's largest derivatives exchange group — home of SOFR, equity-index, FX and commodity futures. Appears throughout as the reference US futures venue/CCP (Module 15). See [Module 3](./module-03-trade-lifecycle.md), [Module 4](./module-04-equity.md), [Module 6](./module-06-fx.md). |
| **DTC** | Depository Trust Company | The US Central Securities Depository (part of DTCC). See [Module 1](./module-01-fundamentals.md), [Module 4](./module-04-equity.md), [Module 13](./module-13-parties-leis.md). |
| **DTCC** | Depository Trust & Clearing Corporation | US post-trade infrastructure group — parent of DTC, NSCC and FICC, and operator of the DTCC GTR trade repositories. See [Module 3](./module-03-trade-lifecycle.md), [Module 4](./module-04-equity.md), [Module 5](./module-05-fixed-income.md). |
| **EBS** | Electronic Broking Services | Interdealer electronic FX spot trading platform (CME Group). See [Module 3](./module-03-trade-lifecycle.md), [Module 6](./module-06-fx.md). |
| **FCM** | Futures Commission Merchant | A US clearing broker that gives clients access to a futures CCP and holds their margin. See [Module 7](./module-07-commodities.md), [Systems Landscape](./systems-landscape.md). |
| **FICC** | Fixed Income Clearing Corporation | DTCC's CCP for US Treasury and agency MBS trades, including repo. See [Module 5](./module-05-fixed-income.md), [Systems Landscape](./systems-landscape.md). |
| **FMI** | Financial Market Infrastructure | Umbrella term for CCPs, CSDs, payment systems and trade repositories — the "plumbing" CPMI-IOSCO's PFMI standards govern. See [Module 4](./module-04-equity.md), [Module 5](./module-05-fixed-income.md), [Module 6](./module-06-fx.md). |
| **GTR** | Global Trade Repository (DTCC) | DTCC's family of trade repositories receiving EMIR, CFTC, ASIC, MAS and other derivative reports. See [Module 6](./module-06-fx.md), [Module 8](./module-08-rates.md), [Module 9](./module-09-credit.md). |
| **HKEX** | Hong Kong Exchanges and Clearing | Operator of the Hong Kong stock and futures exchanges and their clearing houses. See [Module 7](./module-07-commodities.md), [Module 15](./module-15-listed-derivatives.md). |
| **ICE** | Intercontinental Exchange | Global exchange and clearing group (ICE Futures Europe, ICE Clear) — Brent futures, ICE Clear Credit for CDS clearing, and the NYSE's parent company. See [Module 1](./module-01-fundamentals.md), [Module 3](./module-03-trade-lifecycle.md), [Module 6](./module-06-fx.md). |
| **LBMA** | London Bullion Market Association | Trade body that sets the standards (Good Delivery, LBMA Gold Price) for the London OTC gold and silver market. See [Module 7](./module-07-commodities.md). |
| **LME** | London Metal Exchange | The global exchange for base-metal futures (copper, aluminium, nickel); used in the commodities module as the metals venue. See [Module 7](./module-07-commodities.md). |
| **LSE** | London Stock Exchange | The UK's main equity exchange, part of LSEG. See [Module 4](./module-04-equity.md), [Systems Landscape](./systems-landscape.md). |
| **LSEG** | London Stock Exchange Group | Parent group of the LSE, LCH/SwapClear and FTSE Russell. See [Module 3](./module-03-trade-lifecycle.md), [Module 16](../2-reporting/module-16-sftr-reporting.md), [Systems Landscape](./systems-landscape.md). |
| **LVTS** | Large Value Transfer System | Canada's former high-value payment system, replaced by Lynx in 2021. See [Module 4](./module-04-equity.md), [Module 15](./module-15-listed-derivatives.md), [Systems Landscape](./systems-landscape.md). |
| **MX** | Montréal Exchange | Canada's derivatives exchange (TMX Group) — lists BAX, CGB and SXF futures; its trades clear through CDCC. See [Module 3](./module-03-trade-lifecycle.md), [Module 8](./module-08-rates.md), [Module 15](./module-15-listed-derivatives.md). |
| **NASDAQ** | National Association of Securities Dealers Automated Quotations | US electronic equity exchange (now Nasdaq, Inc.); in Canada, Nasdaq CXC/CX2 operate as ATSs. See [Module 1](./module-01-fundamentals.md), [Module 2](./module-02-hierarchy.md), [Module 4](./module-04-equity.md). |
| **NGX** | Natural Gas Exchange | Calgary-based energy exchange and CCP (TMX Group) for Canadian natural gas and power — clears the AECO gas contracts in Module 7. See [Module 3](./module-03-trade-lifecycle.md), [Module 7](./module-07-commodities.md), [Module 25](./module-25-position-deep-dive.md). |
| **NSCC** | National Securities Clearing Corporation | DTCC's CCP for US equities, netting trades through Continuous Net Settlement (CNS). See [Module 4](./module-04-equity.md), [Module 6](./module-06-fx.md), [Module 11](./module-11-risk-exposure.md). |
| **NYSE** | New York Stock Exchange | The largest US equity exchange (MIC `XNYS`), owned by ICE. See [Module 1](./module-01-fundamentals.md), [Module 4](./module-04-equity.md), [Module 10](./module-10-valuation.md). |
| **OCC** | Options Clearing Corporation | The CCP for all US exchange-listed equity options. See [Module 4](./module-04-equity.md), [Module 7](./module-07-commodities.md), [Module 13](./module-13-parties-leis.md). |
| **OTF** | Organised Trading Facility | MiFID II venue category for non-equity instruments (bonds, derivatives) where the operator has discretion over how orders match. See [Module 20](../2-reporting/module-20-mifid-reporting.md). |
| **RM** | Regulated Market | MiFID II's term for a formal exchange (e.g. LSE, Euronext), the top venue category alongside MTF and OTF. See [Module 20](../2-reporting/module-20-mifid-reporting.md). |
| **T2S** | TARGET2-Securities | The Eurosystem's single securities-settlement platform used by EU CSDs. See [Systems Landscape](./systems-landscape.md). |
| **TARGET2** | Trans-European Automated Real-time Gross settlement Express Transfer system | The Eurosystem's euro high-value payment system. See [Systems Landscape](./systems-landscape.md). |
| **TIW** | Trade Information Warehouse | DTCC's central record for credit derivatives (CDS) — lifecycle events and credit-event processing. See [Module 3](./module-03-trade-lifecycle.md), [Module 9](./module-09-credit.md). |
| **TMX** | TMX Group | The Canadian exchange group that owns TSX, TSX Venture, the Montréal Exchange, CDCC, CDS and NGX. See [Module 4](./module-04-equity.md), [Module 15](./module-15-listed-derivatives.md), [Systems Landscape](./systems-landscape.md). |
| **TSX** | Toronto Stock Exchange | Canada's senior equity exchange (TMX Group); "S&P/TSX 60" is its benchmark large-cap index. See [Module 4](./module-04-equity.md), [Module 15](./module-15-listed-derivatives.md), [Systems Landscape](./systems-landscape.md). |

---

## 12. Central Banks, Regulators & Standards Bodies (Additional)

> Central banks, national/provincial regulators, SROs and numbering bodies referenced across the modules, beyond the core list in sections 08–09.

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **AMF** | Autorité des marchés financiers | Québec's securities regulator (one of the Canadian CSA members); also the name of France's markets regulator. See [Systems Landscape](./systems-landscape.md). |
| **ANNA** | Association of National Numbering Agencies | Global body of the national agencies that allocate ISINs; co-owns the ANNA-DSB. See [Module 2](./module-02-hierarchy.md), [Module 18](../2-reporting/module-18-upi-uti-dsb-deep-dive.md), [Module 19](./module-19-interest-rate-swap-deep-dive.md). |
| **ASC** | Alberta Securities Commission (in accounting context: Accounting Standards Codification, e.g. ASC 820) | Alberta's securities regulator (NGX's primary regulator); separately, "ASC 820" is the US GAAP fair-value standard. See [Module 7](./module-07-commodities.md), [Module 10](./module-10-valuation.md), [Module 22](./module-22-hedging-deep-dive.md). |
| **ASIC** | Australian Securities and Investments Commission | Australia's markets regulator and derivatives trade-reporting regime. See [Module 26](./module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md). |
| **BIS** | Bank for International Settlements | The "central bank of central banks" in Basel — hosts BCBS and CPMI and runs the Triennial FX Survey. See [Module 6](./module-06-fx.md), [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **CSSF** | Commission de Surveillance du Secteur Financier | Luxembourg's financial regulator (an EU NCA). See [Systems Landscape](./systems-landscape.md). |
| **DMO** | Debt Management Office (UK) | Executive agency of HM Treasury that issues and manages UK government debt (gilts) — subject of Module 17. See [Module 4](./module-04-equity.md), [Module 5](./module-05-fixed-income.md), [Module 6](./module-06-fx.md). |
| **DSB** | Derivatives Service Bureau (ANNA-DSB) | The ANNA-owned utility that issues ISINs for OTC derivatives and is the sole UPI issuer (Module 18). See [Module 2](./module-02-hierarchy.md), [Module 18](../2-reporting/module-18-upi-uti-dsb-deep-dive.md), [Module 19](./module-19-interest-rate-swap-deep-dive.md). |
| **EBA** | European Banking Authority | EU authority setting prudential/banking rules (sister body of ESMA). See [Systems Landscape](./systems-landscape.md). |
| **ECB** | European Central Bank | The euro area's central bank; administers €STR. See [Module 24](./module-24-basis-points-deep-dive.md), [Systems Landscape](./systems-landscape.md). |
| **ESCB** | European System of Central Banks | The ECB plus the national central banks of all EU member states. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **FOMC** | Federal Open Market Committee | The US Federal Reserve committee that sets the policy rate. See [Module 24](./module-24-basis-points-deep-dive.md). |
| **IIROC** | Investment Industry Regulatory Organization of Canada | Former Canadian dealer SRO, merged with MFDA into CIRO in 2023. See [Systems Landscape](./systems-landscape.md). |
| **MAS** | Monetary Authority of Singapore | Singapore's central bank and financial regulator (also a derivatives trade-reporting regime). See [Module 26](./module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md). |
| **MFDA** | Mutual Fund Dealers Association of Canada | Former mutual-fund dealer SRO, merged with IIROC into CIRO in 2023. See [Systems Landscape](./systems-landscape.md). |
| **MI** | Multilateral Instrument (Canadian securities rule, e.g. MI 96-101) | A rule adopted by some (not all) CSA jurisdictions — MI 96-101 is the derivatives trade-reporting rule outside Ontario/Québec. See [Module 5](./module-05-fixed-income.md), [Module 6](./module-06-fx.md), [Module 7](./module-07-commodities.md). |
| **RBI** | Reserve Bank of India | India's central bank — relevant to INR NDFs. See [Module 26](./module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md). |
| **SRO** | Self-Regulatory Organization | An industry body with delegated regulatory powers over its members (e.g. CIRO, FINRA). See [Module 4](./module-04-equity.md), [Module 5](./module-05-fixed-income.md), [Module 6](./module-06-fx.md). |
| **SSM** | Single Supervisory Mechanism | The ECB-led banking-supervision system for significant euro-area banks. See [Systems Landscape](./systems-landscape.md). |
| **UMIR** | Universal Market Integrity Rules | CIRO's trading-conduct rules for Canadian equity marketplaces. See [Module 3](./module-03-trade-lifecycle.md), [Module 4](./module-04-equity.md). |

---

## 13. Regulatory Reporting Terms & Report Codes

> Counterparty classifications, MiFIR transparency terms, UK DMO terms, and the four-letter SFTR / EMIR REFIT action-type and SFT-type codes that appear as literal field values.

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **AIF** | Alternative Investment Fund | Non-UCITS EU fund (hedge, private equity, real estate) regulated under AIFMD. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **CDE** | Critical Data Elements (CPMI-IOSCO) | The globally harmonised set of derivative reporting fields that EMIR REFIT, CFTC and other regimes aligned to. See [Module 21](../2-reporting/module-21-isda-product-taxonomy-deep-dive.md). |
| **COBS** | Conduct of Business Sourcebook | The FCA Handbook chapter of client-conduct rules (best execution, client categorisation). See [Module 20](../2-reporting/module-20-mifid-reporting.md). |
| **COLU** | Collateral update (report action type) | SFTR action type carrying a change in the collateral posted against an SFT. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **CORR** | Correction (report action type) | Action type correcting an earlier, wrongly populated report. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **DBV** | Delivery by Value | CREST mechanism delivering a basket of gilts by value to collateralise overnight cash (used for GC repo in the UK). See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **EROR** | Error (report action type) | Action type cancelling a report that should never have been sent. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **ETRM** | Early termination (report action type) | Action type reporting a transaction ending before its scheduled maturity. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **FC** | Financial Counterparty (EMIR) | EMIR classification for banks, investment firms, insurers, UCITS/AIFs and pension funds — drives clearing, margin and reporting obligations. See [Module 16](../2-reporting/module-16-sftr-reporting.md), [Module 20](../2-reporting/module-20-mifid-reporting.md). |
| **FIRDS** | Financial Instruments Reference Data System | ESMA's reference-data database of instruments admitted to EU venues — used to decide whether an instrument is in MiFIR scope. See [Module 20](../2-reporting/module-20-mifid-reporting.md). |
| **GC** | General Collateral | A repo where any security from an agreed basket can be delivered, versus a "specials" repo on one named security. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **GEMM** | Gilt-Edged Market Maker | A primary dealer in UK gilts, obliged to bid in DMO auctions and make markets (Module 17). See [Module 5](./module-05-fixed-income.md), [Module 17](../2-reporting/module-17-dmo-uk-reporting.md). |
| **LIS** | Large in Scale | MiFIR size threshold above which pre-/post-trade transparency can be waived or deferred. See [Module 20](../2-reporting/module-20-mifid-reporting.md). |
| **MAR** | Market Abuse Regulation | EU/UK regulation on insider dealing and market manipulation; also the FCA Handbook's Market Conduct sourcebook. See [Module 20](../2-reporting/module-20-mifid-reporting.md). |
| **MARU** | Margin update (report action type) | SFTR action type reporting margin posted/received for a cleared SFT. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **MAT** | Made Available to Trade | A determination that a cleared OTC derivative must be traded on a venue (SEF in the US, MTF/OTF in the EU). See [Module 21](../2-reporting/module-21-isda-product-taxonomy-deep-dive.md). |
| **MGLD** | Margin Lending (SFTR Type of SFT) | SFTR code for a margin lending transaction. See [Module 16](../2-reporting/module-16-sftr-reporting.md), [Module 18](../2-reporting/module-18-upi-uti-dsb-deep-dive.md). |
| **MODI** | Modification (report action type) | Action type reporting a change to an existing transaction's terms. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **NEWT** | New (report action type) | SFTR/EMIR REFIT action type for the first report of a new transaction. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **NFC** | Non-Financial Counterparty (EMIR; NFC+ / NFC- = above / below the clearing threshold) | EMIR classification for corporates; NFC+ firms exceed the clearing threshold and carry fuller obligations. See [Module 16](../2-reporting/module-16-sftr-reporting.md), [Module 20](../2-reporting/module-20-mifid-reporting.md), [Module 22](./module-22-hedging-deep-dive.md). |
| **PAOF** | Post Auction Option Facility | UK DMO facility letting successful gilt auction bidders buy additional stock after an auction. See [Module 17](../2-reporting/module-17-dmo-uk-reporting.md). |
| **POSC** | Position component (report action type) | Action type for a trade that has been included in a reported position. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **REUU** | Reuse update (report action type) | SFTR action type reporting how received collateral has been reused. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **SBSC** | Sell-Buy Back / Buy-Sell Back (SFTR Type of SFT) | SFTR code for a buy-sell back or sell-buy back transaction. See [Module 16](../2-reporting/module-16-sftr-reporting.md), [Module 18](../2-reporting/module-18-upi-uti-dsb-deep-dive.md). |
| **SFT** | Securities Financing Transaction | Repo, reverse repo, securities lending/borrowing, buy-sell back and margin lending — the transactions SFTR covers. See [Module 5](./module-05-fixed-income.md), [Module 12](./module-12-collateral-margin.md), [Module 14](../2-reporting/module-14-regulatory-reporting.md). |
| **SLEB** | Securities Lending / Borrowing (SFTR Type of SFT) | SFTR code for a securities or commodities lending/borrowing transaction. See [Module 16](../2-reporting/module-16-sftr-reporting.md), [Module 18](../2-reporting/module-18-upi-uti-dsb-deep-dive.md). |
| **SMS** | Standard Market Size | MiFIR quote size up to which a Systematic Internaliser must honour its published quotes. See [Module 20](../2-reporting/module-20-mifid-reporting.md). |
| **STO** | Share Trading Obligation (MiFIR Art. 23) | MiFIR rule requiring EU-listed shares to be traded on a venue or SI rather than OTC, with narrow exceptions. See [Module 20](../2-reporting/module-20-mifid-reporting.md). |
| **UCITS** | Undertakings for Collective Investment in Transferable Securities | EU regulated retail fund framework; a UCITS is an FC under EMIR. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **VALU** | Valuation update (report action type) | Action type carrying a daily mark-to-market update. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **XOFF** | Off-exchange (MIC-style venue code for OTC trades) | The value put in MiFIR's trading-venue field when a trade was executed OTC, not on a venue. See [Module 20](../2-reporting/module-20-mifid-reporting.md). |

---

## 14. Currencies, Benchmarks, Products & Valuation Terms

> ISO currency codes, commodity and futures contract codes, additional benchmarks, and pricing/accounting shorthand.

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **AECO** | Alberta Energy Company (AECO-C hub) | Alberta's natural-gas pricing hub — the Canadian benchmark for gas contracts cleared on NGX. See [Module 3](./module-03-trade-lifecycle.md), [Module 7](./module-07-commodities.md). |
| **ALM** | Asset-Liability Management | Managing the mismatch between a firm's assets and liabilities (rates, liquidity) — a key hedging driver. See [Module 22](./module-22-hedging-deep-dive.md). |
| **APR** | Annual Percentage Rate | Annualised interest rate quoted without compounding — loan/consumer-credit terminology. Bonds don't quote an APR: they have a fixed coupon rate, and the yield (YTM) is the APR-like, price-adjusted effective annual return. See [Module 1](./module-01-fundamentals.md). |
| **BAX** | Three-Month Canadian Bankers' Acceptance Futures | Montréal Exchange's legacy short-term CAD interest-rate future (being replaced by CORRA futures). See [Module 8](./module-08-rates.md). |
| **CAD** | Canadian Dollar (ISO 4217) | Currency code. See [Module 1](./module-01-fundamentals.md), [Module 2](./module-02-hierarchy.md), [Module 3](./module-03-trade-lifecycle.md). |
| **CCR** | Counterparty Credit Risk | The risk that a counterparty defaults before a trade's final settlement. See [Module 11](./module-11-risk-exposure.md). |
| **CCS** | Cross-Currency Swap | Swap exchanging principal and periodic interest in two currencies — see the Cross-Currency Swap worked example. |
| **CD** | Certificate of Deposit | Short-term, fixed-term bank deposit issued as a tradable money-market instrument. See [Module 5](./module-05-fixed-income.md). |
| **CDX** | Credit Default Swap Index (Markit CDX) | Family of North American/EM credit indices traded as index CDS. See [Module 2](./module-02-hierarchy.md), [Module 9](./module-09-credit.md), [Module 21](../2-reporting/module-21-isda-product-taxonomy-deep-dive.md). |
| **CGB** | Ten-Year Government of Canada Bond Futures | Montréal Exchange's benchmark Canadian bond future. See [Module 3](./module-03-trade-lifecycle.md), [Module 8](./module-08-rates.md). |
| **CP** | Commercial Paper | Short-term (≤ 1 year) unsecured money-market debt issued by corporations and banks. See [Module 2](./module-02-hierarchy.md), [Module 5](./module-05-fixed-income.md). |
| **CS01** | Credit Spread 01 | Change in a credit position's value for a 1 bp move in its credit spread — the credit analogue of DV01. See [Module 24](./module-24-basis-points-deep-dive.md). |
| **DCF** | Discounted Cash Flow | Valuation method that sums the present values of all future cash flows. See [Module 10](./module-10-valuation.md), [Module 24](./module-24-basis-points-deep-dive.md). |
| **EM** | Emerging Markets | Developing-economy markets/currencies, often with capital controls (hence NDFs). See [Module 26](./module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md). |
| **EOD** | End of Day | The daily cut-off snapshot used for positions, valuations and most regulatory reporting. See [Module 25](./module-25-position-deep-dive.md). |
| **EUR** | Euro (ISO 4217) | Currency code. See [Module 1](./module-01-fundamentals.md), [Module 5](./module-05-fixed-income.md), [Module 14](../2-reporting/module-14-regulatory-reporting.md). |
| **FX** | Foreign Exchange | The market for exchanging one currency for another — Module 6. See [Module 1](./module-01-fundamentals.md), [Module 2](./module-02-hierarchy.md), [Module 3](./module-03-trade-lifecycle.md). |
| **GAAP** | Generally Accepted Accounting Principles | A country's accounting rulebook — usually "US GAAP" (FASB). See [Module 10](./module-10-valuation.md). |
| **GBP** | Pound Sterling (ISO 4217) | Currency code. See [Module 16](../2-reporting/module-16-sftr-reporting.md), [Module 17](../2-reporting/module-17-dmo-uk-reporting.md), [Module 25](./module-25-position-deep-dive.md). |
| **GoC** | Government of Canada | Issuer of Canadian federal bonds and T-bills, auctioned by the Bank of Canada. See [Module 5](./module-05-fixed-income.md). |
| **IBOR** | Interbank Offered Rate | Generic name for survey-based benchmarks like LIBOR and CDOR, now largely discontinued. See [Module 8](./module-08-rates.md). |
| **IFRS** | International Financial Reporting Standards | Accounting standards issued by the IASB (e.g. IFRS 9 hedge accounting, IFRS 13 fair value). See [Module 10](./module-10-valuation.md), [Module 22](./module-22-hedging-deep-dive.md). |
| **IMM** | International Monetary Market (dates) | Standard quarterly dates (third Wednesday/20th of Mar, Jun, Sep, Dec) used for futures and CDS maturities. |
| **INR** | Indian Rupee (ISO 4217) | Currency code — a non-convertible currency typically traded as an NDF. See [Module 26](./module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md). |
| **IR** | Interest Rate | Short for the Rates asset class / an interest-rate product (e.g. "IR Swap"). See [Module 1](./module-01-fundamentals.md), [Module 8](./module-08-rates.md), [Module 9](./module-09-credit.md). |
| **JGB** | Japanese Government Bond | Government bond of Japan. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **JPY** | Japanese Yen (ISO 4217) | Currency code. See [Module 6](./module-06-fx.md), [Module 16](../2-reporting/module-16-sftr-reporting.md), [Module 24](./module-24-basis-points-deep-dive.md). |
| **LGD** | Loss Given Default | The share of exposure lost if a counterparty defaults (1 − recovery rate). |
| **LTV** | Loan-to-Value | Ratio of a loan to the value of the collateral securing it. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |
| **MER** | Management Expense Ratio | Annual fund operating cost as a percentage of assets (Canadian term for an ETF/mutual-fund fee). See [Module 24](./module-24-basis-points-deep-dive.md). |
| **PLC** | Public Limited Company | UK legal-form suffix for a publicly-listed company. See [Module 4](./module-04-equity.md), [Systems Landscape](./systems-landscape.md). |
| **PV** | Present Value | Today's value of a future cash flow, discounted at the appropriate rate. See [Module 10](./module-10-valuation.md), [Module 26](./module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md). |
| **RFR** | Risk-Free Rate | Overnight, transaction-based benchmark (SOFR, SONIA, €STR, CORRA) that replaced IBORs. See [Module 8](./module-08-rates.md), [Module 14](../2-reporting/module-14-regulatory-reporting.md), [Module 19](./module-19-interest-rate-swap-deep-dive.md). |
| **S&P** | Standard & Poor's | Index provider (S&P 500, S&P/TSX 60) and credit-rating agency. See [Module 2](./module-02-hierarchy.md), [Module 4](./module-04-equity.md), [Module 10](./module-10-valuation.md). |
| **SPAN** | Standard Portfolio Analysis of Risk | CME's portfolio-based method for calculating futures/options initial margin. See [Module 15](./module-15-listed-derivatives.md). |
| **€STR** | Euro Short-Term Rate | The euro area's overnight risk-free benchmark, published by the ECB. See [Module 1](./module-01-fundamentals.md), [Module 8](./module-08-rates.md), [Module 19](./module-19-interest-rate-swap-deep-dive.md). |
| **SXF** | S&P/TSX 60 Index Standard Futures | Montréal Exchange's benchmark Canadian equity-index future. See [Module 15](./module-15-listed-derivatives.md). |
| **USD** | US Dollar (ISO 4217) | Currency code. See [Module 1](./module-01-fundamentals.md), [Module 2](./module-02-hierarchy.md), [Module 4](./module-04-equity.md). |
| **WTI** | West Texas Intermediate | US crude-oil benchmark grade, priced at Cushing, Oklahoma (CME/NYMEX futures). See [Module 7](./module-07-commodities.md), [Module 10](./module-10-valuation.md), [Module 15](./module-15-listed-derivatives.md). |
| **XAU** | Gold, one troy ounce (ISO 4217 commodity code) | ISO code used for gold in FX-style quoting (e.g. XAU/USD). See [Module 7](./module-07-commodities.md). |

---

## 15. Systems, Messaging & Technology

> Trading-system categories, messaging standards and data formats that a reporting/IT engineer meets when wiring the flow end to end.

| Abbreviation | Full Form | Meaning |
|---|---|---|
| **API** | Application Programming Interface | A programmatic interface between systems (e.g. the ANNA-DSB API for UPI lookups). See [Module 18](../2-reporting/module-18-upi-uti-dsb-deep-dive.md). |
| **CNS** | Continuous Net Settlement | NSCC's process that nets each member's trades into one daily position per security. See [Module 3](./module-03-trade-lifecycle.md), [Module 4](./module-04-equity.md). |
| **CTM** | Central Trade Manager (DTCC) | DTCC's institutional trade-matching platform for cash securities. See [Module 3](./module-03-trade-lifecycle.md), [Module 4](./module-04-equity.md), [Systems Landscape](./systems-landscape.md). |
| **DMA** | Direct Market Access | Electronic access letting a client route orders straight to an exchange through a broker's infrastructure. See [Module 15](./module-15-listed-derivatives.md). |
| **EMS** | Execution Management System | Front-office system that routes orders to venues and manages execution. See [Module 3](./module-03-trade-lifecycle.md), [Module 4](./module-04-equity.md), [Module 15](./module-15-listed-derivatives.md). |
| **FIX** | Financial Information eXchange (protocol) | The standard electronic messaging protocol for orders and executions between OMS/EMS, brokers and venues. See [Module 3](./module-03-trade-lifecycle.md), [Module 4](./module-04-equity.md), [Systems Landscape](./systems-landscape.md). |
| **FpML** | Financial products Markup Language | XML standard for describing OTC derivative trades — used in confirmations and many trade-repository submissions. See [Module 3](./module-03-trade-lifecycle.md), [Module 21](../2-reporting/module-21-isda-product-taxonomy-deep-dive.md), [Module 23](./module-23-otc-forward-swap-option-deep-dive.md). |
| **OMS** | Order Management System | Front-office system that captures and manages orders before execution. See [Module 3](./module-03-trade-lifecycle.md), [Module 4](./module-04-equity.md), [Module 15](./module-15-listed-derivatives.md). |
| **POJO** | Plain Old Java Object | A simple Java class without framework dependencies — used here to model trade records. |
| **PvP** | Payment versus Payment | Settlement mechanism ensuring both currency legs of an FX trade move together (CLS) — the FX analogue of DvP. See [Module 3](./module-03-trade-lifecycle.md), [Module 6](./module-06-fx.md), [Module 7](./module-07-commodities.md). |
| **RDP** | Regulatory Data Platform | The firm's central platform that sources, enriches and submits trade/position data for regulatory reporting. See [Module 26](./module-26-otc-derivative-usd-cad-forward-complete-lifecycle.md). |
| **RFQ** | Request for Quote | Trading protocol where a client asks one or more dealers for a price (typical for OTC bonds/derivatives). |
| **SWIFT** | Society for Worldwide Interbank Financial Telecommunication | The interbank messaging network (MT/ISO 20022 MX messages) for payments, settlement instructions and confirmations. See [Module 3](./module-03-trade-lifecycle.md), [Module 6](./module-06-fx.md), [Systems Landscape](./systems-landscape.md). |
| **UTC** | Coordinated Universal Time | The time standard required for execution timestamps in regulatory reports. See [Module 3](./module-03-trade-lifecycle.md). |
| **XML** | Extensible Markup Language | The text format used by ISO 20022, FpML and most regulatory reporting schemas. See [Module 14](../2-reporting/module-14-regulatory-reporting.md), [Module 16](../2-reporting/module-16-sftr-reporting.md), [Module 21](../2-reporting/module-21-isda-product-taxonomy-deep-dive.md). |
| **XSD** | XML Schema Definition | The file that defines a valid XML message structure — regulators publish XSDs for report validation. See [Module 16](../2-reporting/module-16-sftr-reporting.md). |

---

**How to use this glossary:** if a reporting field or conversation uses an acronym you don't recognize, check here first — most entries link back to the module section where the underlying concept is taught with worked numbers, not just defined.

---

[← Back to Index](../../index.md)
