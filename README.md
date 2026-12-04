# Power BI Vehicle Insurance Claims & Risk Analytics

A six-page, interactive executive Business Intelligence report built in **Power BI Desktop**, transforming a 100-policy motor vehicle insurance portfolio (2014–2018) across 11 Indian states into real-time underwriting, claims severity, and renewal insights.

---

## Executive KPIs & Headline Findings

| Metric | Portfolio Result | Analytical Takeaway |
| :--- | :---: | :--- |
| **Total Policies** | **100** | Zero blank cells or duplicate keys across 20 cities and 11 states |
| **Total Gross Premium** | **₹14,73,003 (₹1.47M)** | Average ₹14,730 per policy across ₹9.58 Cr Total Insured Value (IDV) |
| **Total Claims Paid** | **₹63,30,337 (₹6.33M)** | 41 active paid-claim policies vs. 59 claim-free policies |
| **Average Policy Loss Ratio** | **618.67%** | Driven by mid-life vehicles (17–20 yrs) and High-Risk policies |
| **Active Claim Frequency** | **41.0%** | Reconciled directly against the companion Excel KPI workbook |
| **Digital Channel Share** | **71.0%** | 37% Web Portal + 34% Mobile App, delivering 75% of total premium |
| **Policy Renewal Rate** | **59.0%** | 59 renewed, 32 expired/lapsed (100% High Risk), and 9 pending review |

---

## Six Key Analytical Insights
1. **Tamil Nadu Leads Portfolio Scale:** Accounts for 23 policies and ₹4,62,663 in gross premium, making it the largest state market.
2. **Comprehensive Coverage Dominates:** Generates ₹7,05,760 in gross premium and ₹33,50,406 in claims paid—the highest volume of any coverage tier.
3. **Mid-Age Vehicles Drive Severity:** Vehicles aged **17 to 20 years** incur **₹28,47,527** in claims with an average loss ratio of **1,131.20%**.
4. **Nissan Tops Brand Claim Payouts:** Nissan records **₹19,58,514** in claims paid across 12 policies (30.9% of total payouts).
5. **Extreme Risk Concentration:** The **39 High-Risk policies** account for **₹63,02,637** of the ₹63,30,337 total claims paid (**99.6%** of payouts).
6. **Deterministic Lapse Pattern:** All **32 lapsed policies** sit in the High-Risk tier, whereas all **27 Low-Risk policies** renewed cleanly.

---

## Data Model & Six-Page Report Architecture

* **Power Query (M) ETL:** 10-step transformation pipeline enforcing strict types (Fixed Decimal Currency, Whole Numbers, Dates), `Trim` & `Clean` sanitization, and 3 custom helper columns (`Vehicle_Age_Band`, `Age_Group`, `Channel_Type`).
* **Star Schema Model:** Dedicated `Date_Table` dimension joined via a single-direction `1:*` relationship to `Raw_Data[Policy_Start_Date]`, paired with a dedicated `_Measures` table housing **18 DAX measures**.
* **Interactive UX:** 5 synced cross-page slicers (`Policy_Type`, `Vehicle_Type`, `Claim_Status`, `Policy_Channel`, `Risk_Category`), drill-down hierarchies, policy-level drill-through, and a one-click **Clear all slicers** bookmark.

| Page | Report Screen | Focus Area |
| :---: | :--- | :--- |
| **1** | **Executive Overview** | 6 KPI scorecards, Risk & Claim Status donuts, State bar chart, and 2014–2018 trend line |
| **2** | **Portfolio Performance** | Coverage tier profitability and OEM brand claim payouts |
| **3** | **Risk & Loss Ratio** | Vehicle age band severity and loss ratio concentration |
| **4** | **Customer & Channel** | Digital vs. offline acquisition mix and customer age distribution |
| **5** | **Renewal & Strategy** | Risk-tiered retention outcomes (Renewed, Lapsed, Pending Review) |
| **6** | **Master Executive Summary** | Consolidated 12-KPI financial, risk, and renewal scorecard with dynamic DAX narrative |

---

## Repository Deliverables
* 📊 **`Vehicle Insurance.pbix`** — Complete Power BI Desktop semantic model, DAX measures, and 6-page interactive report.
* 📑 **`Power BI Vehicle Insurance Claims & Risk Analytics Case Study.pdf`** — 8-page technical case study with M-code steps, star schema diagram, and complete DAX catalog.
* 🖥️ **`Vehicle_Insurance_Presentation_Animated_powerbi.pptx`** — 17-slide executive presentation deck.
