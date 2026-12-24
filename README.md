# 2027 Military Pay Tables (Open CSV & JSON Dataset)

> **Updated December 24, 2026** — Clean, machine-readable **CSV & JSON** tables for all **27 U.S. DFAS pay grades** (`E-1`–`E-9`, `W-1`–`W-5`, `O-1E`–`O-3E`, `O-1`–`O-10`), anchored to the official **2026 DFAS baseline** and modeling all **3 active FY2027 legislative scenarios** with statutory pay caps applied.

Prefer an instant interactive calculator (with Reserve 4-MUTA drill pay, 26-base BAH, state tax residence, special pays, and BRS vs. High-3 pension preview)?

- **Interactive Calculator (Free, No Signup):** [2027MilitaryPayCalculator.com](https://2027militarypaycalculator.com/)
- **Live Dec 2026 Legislative Status Tracker:** [FY2027 NDAA Pay Raise Status](https://2027militarypaycalculator.com/2027-ndaa-pay-raise-status)
- **Reserve & National Guard Drill Pay (`1/4/48 MUTA + 14-Day AT`):** [2027 Reserve Drill Pay Calculator](https://2027militarypaycalculator.com/2027-reserve-drill-pay-calculator)
- **26 Major U.S. Base Housing Allowances:** [2027 BAH Calculator](https://2027militarypaycalculator.com/2027-bah-calculator)
- **E-5 / E-6 / E-7 NCO Breakdown:** [2027 E-5, E-6 & E-7 Military Pay](https://2027militarypaycalculator.com/2027-e5-e6-e7-military-pay)
- **2027 BRS vs. High-3 & TSP Limits (`$24,500 → $25,500`):** [Retirement & TSP Matching Guide](https://2027militarypaycalculator.com/blog/2027-brs-vs-high-3-retirement-tsp-guide)
- **Special & Incentive Pays (FSA, IDP, HDIP, Flight, Sea, FLPB):** [2027 Special Pay Rates Guide](https://2027militarypaycalculator.com/blog/2027-military-special-pay-rates-guide)
- **Tax-Free Allowances (DFAS BAS & Meal Deductions):** [2027 BAH & BAS Guide](https://2027militarypaycalculator.com/bah-bas-2027)
- **Data Anchors & Citations (`37 U.S.C. § 1009`, DFAS, DTMO, TSP):** [Sources & Methodology](https://2027militarypaycalculator.com/methodology)

---

## Current Legislative Status (December 22, 2026)

On **December 16, 2026**, the U.S. House of Representatives voted **205–216** to reject **H.R. 11244** (*FY2027 National Defense Authorization Act*), and on **December 20, 2026**, a Senate cloture vote fell short (**56–42**). **The Senate has adjourned for 2026**, breaking Congress's 65-year consecutive NDAA streak — final action shifts to the **120th Congress convening January 3, 2027**. Under `37 U.S.C. § 1009`, basic pay defaults to the **3.6% statutory Employment Cost Index (ECI)** adjustment unless Congress enacts an alternative bill.

---

## Included Files (`/data`)

| File | Description |
|---|---|
| [`data/2026-dfas-baseline.csv`](data/2026-dfas-baseline.csv) | Official 2026 DFAS monthly basic pay baseline (all 27 grades × 15 YOS buckets) |
| [`data/2027-ndaa-hr11244-6-5-projected.csv`](data/2027-ndaa-hr11244-6-5-projected.csv) | H.R. 11244 compromise projection (`6.0%` E-1..O-3 & Warrant / `5.0%` O-4+) |
| [`data/2027-plan-7-6-5-projected.csv`](data/2027-plan-7-6-5-projected.csv) | Earlier tiered proposal (`7.0%` E-1..E-5 / `6.0%` E-6..O-3 & Warrant / `5.0%` O-4+) |
| [`data/2027-eci-3-6-statutory-projected.csv`](data/2027-eci-3-6-statutory-projected.csv) | Statutory `3.6%` ECI fallback (`37 U.S.C. § 1009`) |
| [`data/2027-bah-26-major-bases-e5-est.csv`](data/2027-bah-26-major-bases-e5-est.csv) | 26 major U.S. Military Housing Area E-5 baseline estimates (With / Without Dependents) |
| [`data/2027-military-pay-tables.json`](data/2027-military-pay-tables.json) | Combined JSON dataset including BAS rates, metadata, and all 3 scenarios |

### Reserve / National Guard Drill Pay Formula
- `1 MUTA = monthly_basic_pay / 30`
- `1 Drill Weekend (4 MUTA) = (monthly_basic_pay / 30) * 4`
- `14-Day Annual Training = (monthly_basic_pay / 30) * 14`

### Disclaimer
Independent reference dataset for budgeting and software modeling; **not affiliated with the U.S. Department of Defense (DoD) or DFAS**. Statutory pay caps (`$15,408.30` Level V for O-6 and below; `$18,999.90` Level II for O-7–O-10 in 2026 baseline) are scaled proportionally in projections. Verify official enacted entitlements on `dfas.mil` and your myPay LES.

## License
MIT License.
