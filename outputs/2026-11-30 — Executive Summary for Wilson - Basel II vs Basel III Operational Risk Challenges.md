# Executive Summary for Wilson: How Difficult is Operational Risk (Basel II vs. Basel III Reform & Comparison with Credit Risk IRB)

**Date**: 2026-11-30  
**Prepared For**: Wilson Yap  
**Context**: Follow-up to project scoping discussion with Chee Hian Tan on Operational Risk implementation difficulty, Basel II vs. Basel III Operational Risk reforms, and effort relative to Optional Credit Risk IRB.  
**Vault References**:
* [[Basel II vs Basel III Operational Risk Challenges]]
* [[Standardised Measurement Approach]]
* [[raw/BCBS_and_Industry_Basel2_vs_Basel3_OpRisk_Challenges.md]]
* [[raw/OPE.pdf]]

---

## 1. Bottom-Line Answer for Wilson (TL;DR)

1. **How difficult is Basel III Operational Risk?**  
   **Low-to-Moderate (Formulaic, Not Modelled).** Chee Hian's summary is 100% accurate: under the **Basel III Reform** (Standardised Measurement Approach / Revised Standardised Approach, `BCBS d424` / `OPE25`), **all internal statistical models are abolished**. Operational risk capital is computed via a **prescribed, deterministic regulatory formula** (`ORC = BIC × ILM`) using 3 years of financial statements and 10 years of historical internal loss data.
2. **Is it like Basel II Operational Risk?**  
   **No — it is much simpler to calculate than Basel II Advanced (AMA), though stricter on data governance than Basel II Basic (BIA).** Basel II had two extremes: overly crude Gross Income percentages (`BIA` / `TSA`) or notoriously complex, unstable 99.9% VaR actuarial tail models (`AMA`). Basel III scrapped all three in favor of one transparent formula.
3. **Where does the real effort lie in Basel III Ops Risk?**  
   Not in math or statistical modelling, but in **upfront Data Mapping & Cleansing**:
   * **Finance / GL Mapping**: Mapping General Ledger P&L and asset lines accurately into the **Business Indicator (BI)** subcomponents (`ILDC`, `SC`, `FC`) using Basel's absolute-value and `max()` rules, reconciled to audited financials.
   * **10-Year Loss Data Governance**: Cleansing historical operational loss events (separating Credit-Risk boundary losses, tracking cash recoveries vs. receivables, and grouping root-cause events) to feed the **Internal Loss Multiplier (ILM)** *(note: for Bucket 1 banks or jurisdictions setting `ILM = 1`, even the ILM calculation simplifies to `1.0`)*.
4. **How does it compare to Credit Risk IRB (marked Optional in the proposal)?**  
   **Orders of magnitude lighter.** Credit Risk IRB requires granular loan-by-loan econometric modelling (`PD`, `LGD`, `CCF`, Effective Maturity), rating workflows, defaulted-exposure treatments, parallel Output Floor (`72.5%`) runs, and multi-year central bank model approval. Keeping **IRB Optional** while delivering **Basel III Ops Risk** keeps core project risk well-contained and predictable.

---

## 2. Why Regulators Reformed Basel II into Basel III Operational Risk (Official References)

| Era / Standard | Official Reference | How It Worked | Why It Was Challenging / Reformed |
| :--- | :--- | :--- | :--- |
| **Basel II — Simpler Approaches (`BIA` & `TSA`)** | **BCBS `d291`** (*Oct 2014*) | Flat `15%` (BIA) or `12%–18%` business-line weights (TSA) multiplied by 3-year **Gross Income (GI)**. | **Flawed proxy**: During the 2008 financial crisis, trading losses & margin compression caused GI (and thus Ops Risk capital) to *fall* right when legal, fraud, and conduct risk spiked. Linear scaling also underestimated large-bank complexity. |
| **Basel II — Advanced Approach (`AMA`)** | **BCBS `d355`** (*Mar 2016*) | Internal actuarial **Loss Distribution Approach (LDA)** models (99.9% VaR) + External Loss Data + Scenario Analysis + Control Factors. | **"Inherent complexity & lack of comparability"**: BCBS found peer banks produced wildly different RWA for identical risks due to unstable extreme-tail assumptions that supervisors could not reliably validate or back-test. |
| **Basel III Reform — Standardised Approach (`SMA / SA`)** | **BCBS `d424`** (*Dec 2017*), **Basel `OPE25`** | **Single non-modelled formula**:<br>1. `BI = ILDC + SC + FC` (3-yr financial statements)<br>2. `BIC` = progressive marginal buckets (`12% / 15% / 18%`)<br>3. `ILM = ln(e - 1 + (LC / BIC)^0.8)` using 10-yr average losses (`LC = 15 × Avg Loss`)<br>4. `ORC = BIC × ILM`; `RWA = 12.5 × ORC` | **Eliminates model risk completely.** Replaces statistical modelling with auditable accounting mappings and historical loss tracking. |

---

## 3. Key Practical Challenges in a Basel III Ops Risk Implementation (Big Banks & Regulator View)

Feedback from global Tier-1 bank associations (**IIF, GFMA, AFME, ORX** — representing institutions such as HSBC, JPMorgan, Citi, Standard Chartered, and DBS) as well as **EBA (EU CRR3)**, **UK PRA (`PS9/24`)**, **MAS (`Notice 637`)**, and **BNM** highlights four practical watch-outs during project delivery:

1. **GL-to-Business Indicator (BI) Mapping & Reconciliation**:
   * Unlike accounting P&L (which nets income and expenses), Basel III requires year-by-year **absolute values** (`|Interest Income - Interest Expense|` capped at `2.25%` of Interest-Earning Assets; `|Trading P&L|`; `|Banking Book P&L|`) and **`max(Income, Expense)`** for fee and other operating lines.
   * Requires clear mapping rules to separate included operating/fee expenses from excluded general administrative expenses (staff salaries, rent, IT maintenance) and adjustments for M&A or divestitures.
2. **10-Year Historical Loss Data Readiness (If `ILM` is Active)**:
   * Requires up to **10 years** (5-year transitional minimum) of clean net operational loss events above the regulatory threshold (`€20k` / local equivalent).
   * **Credit Boundary Exclusion**: Losses related to credit defaults (even if triggered by collateral or documentation errors) must be stripped out of Operational Risk loss data because they already sit in Credit Risk RWA.
   * **Recoveries & Grouping**: Recoveries only count once cash is received (no receivables), and multiple losses from one root-cause incident must be grouped together.
3. **National Discretion on `ILM` (Potential Simplification)**:
   * Under Basel III, **Bucket 1 banks** (`BI <= €1bn`, or `S$1.5bn` under MAS) default to **`ILM = 1`**, meaning capital is simply `BIC` (`12% × BI`).
   * Furthermore, several major jurisdictions (**EU CRR3** and **UK PRA Basel 3.1**) set **`ILM = 1` for all banks** to avoid backward-looking 10-year loss volatility, while still requiring loss data reporting under Pillar 3 (`Templates OR1–OR3`). Confirming the client's bucket and local central bank discretion early can further reduce calculation scope.
4. **Pillar 3 Fixed-Template Reporting (`DIS60`: `ORA`, `OR1–OR3`)**:
   * Banks must disclose 3 years of BI subcomponents (`OR2`), 10 years of historical losses & exclusions (`OR1`), and final `BIC / ILM / RWA` (`OR3`), requiring clean end-to-end lineage from bank GL and loss registers to disclosure reports.

---

## 4. Effort & Risk Comparison: Basel III Ops Risk vs. Credit Risk IRB

To put the proposal snapshot in perspective for Wilson:

| Scoping Area | Basel III Operational Risk (In Scope) | Credit Risk IRB (Confirmed Optional in Proposal) |
| :--- | :--- | :--- |
| **Calculation Logic** | **Fixed Prescribed Formula** (`BI → Buckets → BIC × ILM`). | **Complex Statistical Models** (`PD`, `LGD`, `CCF`, Effective Maturity, correlation formulas, floors). |
| **Bank Data Needed** | **Entity-level 3-year financial statement lines** + **historical loss event table**. | **Granular facility/borrower exposures**, ratings, collateral, default flags, workout cashflows across cycles. |
| **System Build Effort** | **ETL + Accounting Rule Engine + OR1–OR3 Reports** (Straightforward & deterministic). | **Full Credit Risk Engine** (Exposure classification, rating integration, defaulted treatment, RWA & Output Floor parallel runs). |
| **Regulatory Hurdle** | Standard rule verification & audit trail. | **Strict prior supervisory model validation & approval**. |
| **Project Delivery Risk** | **Low–Moderate** (Data mapping & loss data cleanliness). | **High** (Heavy data, quant, and regulatory dependency). |

---

## 5. Ready-to-Send Short Reply for Wilson (Teams / Email)

> Hi Wilson,
>
> To build on Chee Hian's point and benchmark against official **Basel Committee (`BCBS d355` / `d424`)** and **Tier-1 bank industry (`AFME / IIF / ORX`)** references:
>
> 1. **Basel III Ops Risk is Formula-Based, Not Model-Based (Low–Moderate Difficulty):**  
>    Under **Basel II**, advanced banks had to build complex 99.9% VaR statistical tail models (**AMA**), which BCBS abolished in **Basel III** due to excessive complexity and RWA inconsistency across banks. Basel III replaced BIA, TSA, and AMA with a single prescribed **Standardised Approach (`ORC = BIC × ILM`)**:
>    - **3-Year Financial Statements → Business Indicator (`BI`) → Regulatory Buckets (`12% / 15% / 18%`) → `BIC`**
>    - **10-Year Historical Net Loss Data → Loss Component (`15 × Avg Loss`) → `ILM` scaling factor** *(note: for Bucket 1 banks or jurisdictions exercising `ILM = 1` discretion like EU/UK, `ILM` is simply `1`)*.
>
> 2. **Where the Practical Effort Actually Sits (Data Mapping, Not Math):**  
>    - **GL-to-BI Mapping:** Mapping the bank's General Ledger accounts into Basel's Interest/Lease/Dividend, Services, and Financial components (applying Basel's year-by-year absolute-value and `max(income, expense)` rules and reconciling to audited financials).  
>    - **Loss Data Cleansing:** Ensuring the bank's historical loss dataset excludes Credit-Risk boundary events, groups common-cause incidents, and only nets cash-received recoveries, feeding Pillar 3 templates (`OR1–OR3`).
>
> 3. **Far Lighter than Credit Risk IRB (Good that IRB is Optional):**  
>    Unlike **Credit Risk IRB**—which requires loan-level `PD/LGD/CCF` statistical models, rating workflows, defaulted exposure rules, regulatory floors, and lengthy central bank model approval—**Basel III Ops Risk is a deterministic data-mapping and rule-engine build** with predictable scope and timeline.

