# GST Compliance & Reconciliation Analytics — Power BI Dashboard

> **Status: All 8 planned redesigned pages built** — Dual-island data model (`22` tables, `126` measures, `0` errors), all 4 Needle India pages (`NI | Overview`, `NI | Sales & Customers`, `NI | ITC & Suppliers`, `NI | Recon, Tax & RCM`), and all 4 NITC HR pages (`NITC | Overview`, `NITC | Sales & Exports`, `NITC | ITC & GSTR-2B`, `NITC | Tax Payment & Recon`, Royal Indigo `#1D4ED8`) are built, validated (`0` errors), screenshot-captured with **zero scrollbars**, and fully cross-linked (`8/8`). Three legacy pages remain below for reference; PDF export to be added later.

A Power BI Project (`PBIP` / `PBIR` / `TMDL`) analytics dashboard. Built after my June-July 2026 internship at SSAR & Associates, using workbooks I worked on there, with AI assistance. It tracks GST outward supplies, Input Tax Credit (ITC), Reverse Charge Mechanism (RCM), tax payment settlement, and return reconciliations across two separate clients:

- **Needle India** — FY 2025-26 (`April 2025 – March 2026`, annual GST-R9 working sheet)
- **NITC HR** — June 2026 / FY 2026-27 (`GSTR-1` and `GSTR-3B` filings, plus `Dec'25 – Jun'26` ITC reversal/reclaim pool history)

> **Published with permission:** SSAR & Associates approved publishing this project using real client and entity names. Underlying Excel source workbooks, binary `.pbix` files, `.pbi/` folders, caches, and local settings are excluded from this repository.

> **AI disclosure:** AI tools (agentic coding/BI assistants with Power BI Modeling MCP and the Power BI Report Authoring CLI) assisted with workbook auditing, TMDL/PBIR generation, validation, and documentation. Final accounting interpretation and reconciliation sign-off remain subject to manual review against source returns.

---

## Project Purpose

In Indian GST compliance, reconciling accounting books (e.g., Busy) against filed returns (`GSTR-1`, `GSTR-2B`, `GSTR-3B`) and annual working papers (`GSTR-9`) is normally performed across sprawling spreadsheets. This dashboard turns those working papers into a structured, audit-friendly Power BI model that:

1. Keeps **two distinct legal entities completely isolated** (two separate star-schema islands, zero cross-client relationships, never combined).
2. Tracks **control totals** directly against raw Excel detail rows instead of trusting hardcoded summary cells.
3. Surfaces **exceptions and variances neutrally** (with raw source values preserved and unresolved items labeled `to be verified`) so reviewers can inspect differences without losing the audit trail.
4. Uses **Indian Lakh/Crore display** (`Cr` / `L` / `₹`) on new KPI cards and scaled charts while keeping **exact full rupee precision** (`₹ #,0.00`) in tables and tooltips.

---

## Report Pages (Currently Built: 11 — All 8 Planned Pages + 3 Legacy)

Only pages that currently exist in `GST_AI.Report` are listed below:

| Page | Client | Period | Status & Contents |
|---|---|---|---|
| **NI \| Overview** | Needle India | FY 2025-26 | **Redesigned (linked, 0 scrollbars).** Custom theme (`GSTAuditTheme-3e8a1b5c.json`), dark navy left navigation rail (`8/8` designed pages linked), header badge, 5 KPI cards (`Cr`/`L`/`₹` with exact-₹ hover tooltips), `Monthly Sales (₹ Lakhs)` column chart (noting Oct & Nov 2025 have no sales entries), `ITC Closing Balance: Books vs GSTR-3B (₹ Lakhs)` line chart (`Books` / `GSTR-3B` legend), and 3 inset exception callout cards marked `to be verified`. |
| **NI \| Sales & Customers** | Needle India | FY 2025-26 | **Built (linked, 0 scrollbars).** Same design system and nav rail, `Month` and `Party` dropdown slicers (`80px`), 5 KPI cards (`Taxable Sales`, `Output Tax`, `Invoice Value`, `Distinct Docs`, `IGST Diff`), full 12-month `Monthly Sales: Apr 2025 to Mar 2026 (₹ Lakhs)` chart (`Oct'25` & `Nov'25` shown at `₹ 0.0 L`), `Sales by Customer` (all 7 parties), `Supply Type & Tax Slab Mix` (all 7 slabs), and `Books vs GSTR-1 vs GSTR-3B Tie-Out (Exact ₹)` table (`totals: false`). |
| **NI \| ITC & Suppliers** | Needle India | FY 2025-26 | **Built (linked, 0 scrollbars).** Same design system and nav rail, `ITC Category` and `Pending Status` dropdown slicers (`80px`), 5 KPI cards (`Total Non-RCM ITC`, `Capital Goods ITC`, `Input Goods/Services`, `Remaining Unclaimed ITC`, `Not Received (to be verified)`), `Capital Goods vs Input G/S (₹ Lakhs)` (2 bars), `Remaining Unclaimed ITC by Status (Exact ₹)` (3 bars), `Top 10 Suppliers by Non-RCM ITC (₹ Lakhs)` (raw Excel spellings preserved, incl. `Pro Shield Security Solutions` & `Proshield Security Solutions Pvt Ltd`), and `Remaining Unclaimed ITC Invoices — FY 2025-26 (Exact ₹)` (all 10 rows, Total row: `₹ 64,518.50` taxable / `₹ 11,129.74` ITC). |
| **NI \| Recon, Tax & RCM** | Needle India | FY 2025-26 | **Built (linked, 0 scrollbars).** Same design system and nav rail (no cross-table header slicer so the FY bridge always ties), 5 KPI cards (`Opening ITC Diff`, `Input Diff (Busy − 3B)`, `Closing ITC Gap`, `RCM Tax (Sheet)`, `RCM Recon Diff`), `ITC Closing Gap Bridge` (`waterfallChart`, steps 1–3 with native Total = `₹ 23,304.72`, `OutsideEnd` labels), `Monthly Input ITC: Busy vs GSTR-3B & Variance (₹ Lakhs)` combo chart, `RCM Tax by Expense Account` (all 3 bars), `Anna Naumova` inset open-item card (`to be verified`, no cause stated), and `Monthly Recon, Closing Balances & RCM (Exact ₹)` 12-month table (`totals: false` — no totals on running balances). |
| **NITC \| Overview** | NITC HR | June 2026 | **Built (Royal Indigo `#1D4ED8`, linked, 0 scrollbars).** June 2026 return only, strictly isolated from Needle India. 6 KPI cards (`Taxable Value`, `Output Tax`, `Net ITC (3B)`, `Paid via ITC`, `Cash Paid (RCM)`, `Net Documents = 1,741`), `Sales Mix by Type` bar chart (all 4 bars incl. `B2C`) + `%` share table (all 4 rows + Total), `Tax Settlement: ITC vs Cash` bar chart + `GSTR-3B Settlement Split` table (`99.63%` ITC / `0.37%` cash), and 3 open-item cards marked `to be verified`. |
| **NITC \| Sales & Exports** | NITC HR | June 2026 | **Built (Royal Indigo `#1D4ED8`, linked, 0 scrollbars).** 3-column layout: full-height `Top 10 HSN Codes` (all 10 bars), `Sales by Supply Category` (all 5 bars incl. `B2CS`) + `Top 6 Buyers & Export Buckets` (all 6 bars), `EXPWOP Invoices Differing from Portal` (all 4 net-variance rows + Total `₹ 33,12,562 / ₹ 32,20,456 / ₹ 92,106.00`), and `Documents Issued — Table 13` (all 4 doc types + Total `1,763 / 22 / 1,741`). |
| **NITC \| ITC & GSTR-2B** | NITC HR | June 2026 | **Built (Royal Indigo `#1D4ED8`, linked, 0 scrollbars).** Tall-left + stacked-right layout: full-height `Top 10 GSTR-2B Suppliers` (all 10 bars incl. #10 `M/S SINGHANIA RETAIL HOLDINGS (INDIA)` via PBIR `TopN` filter), `ITC Reversal & Reclaim Pool: Dec'25 – Jun'26` combo chart, wide `GSTR-2B ITC by Bucket` (all 5 single-line bars), `GSTR-2B Filing Periods` (all 4 rows + Total), and `Reclaim Working — 82 Rows` (both rows + Total). Open items labeled `to be verified`. |
| **NITC \| Tax Payment & Recon** | NITC HR | June 2026 | **New (Royal Indigo `#1D4ED8`, linked, 0 scrollbars).** 5 KPI cards (`Total Tax Paid = ₹ 17,05,319.00`, `Paid via ITC = ₹ 16.99 L`, `Paid in Cash = ₹ 6,234.00`, `Interest & Late Fee = ₹ 0.00`, `RCM Exact = ₹ 6,233.06`), live `Table VII` payable-vs-paid table (all 8 rows + Total), `Settlement Split by Tax Head: ITC vs Cash` bar chart, `RCM Tax by Vendor` (all 5 raw vendors), and `Cross-Return Tie-Out Summary` (10 verified checks with `Exact` / `Rounding` / `to be verified` badges). |
| **Sales Overview** | Needle India | FY 2025-26 | **Legacy page (repointed, kept for reference).** KPI cards (`NI Total Sales`, `NI Total Tax`, `NI Line Count`), monthly sales column chart, sales by customer bar chart, and `Party` dropdown slicer. |
| **ITC Reconciliation** | Needle India | FY 2025-26 | **Legacy page (repointed, `$`→`₹` fixed, kept for reference).** `NI Closing Gap` card, monthly closing-gap column chart, and monthly ledger table (`Books Balance`, `GSTR-3B Balance`, `Gap` — all in `₹`). |
| **NITC Sales Mix** | NITC HR | June 2026 | **Legacy page (repointed, kept for reference).** `NITC Outward Taxable` card (full number), clustered bar chart of `Sales Type` by `Taxable Value` (sorted largest first with data labels), and legacy footer note. Bars temporarily inherit the theme's Needle India teal (`#0F766E`). |

The Filters pane is collapsed globally (`expanded = false`, `visible = true`) across all 11 pages.

### Screenshots & PDF Export

#### NI | Overview
![NI | Overview](screenshots/ni-overview.png)

#### NI | Sales & Customers
![NI | Sales & Customers](screenshots/ni-sales-customers.png)

#### NI | ITC & Suppliers
![NI | ITC & Suppliers](screenshots/ni-itc-suppliers.png)

#### NI | Recon, Tax & RCM
![NI | Recon, Tax & RCM](screenshots/ni-recon-tax-rcm.png)

#### NITC | Overview
![NITC | Overview](screenshots/nitc-overview.png)

#### NITC | Sales & Exports
![NITC | Sales & Exports](screenshots/nitc-sales-exports.png)

#### NITC | ITC & GSTR-2B
![NITC | ITC & GSTR-2B](screenshots/nitc-itc-gstr2b.png)

#### NITC | Tax Payment & Recon
![NITC | Tax Payment & Recon](screenshots/nitc-tax-payment-recon.png)

#### Sales Overview (Legacy)
![Sales Overview](screenshots/sales-overview.png)

#### ITC Reconciliation (Legacy)
![ITC Reconciliation](screenshots/itc-reconciliation.png)

#### NITC Sales Mix (Legacy)
![NITC Sales Mix](screenshots/nitc-sales-mix.png)

> **PDF export:** PDF export to be added later.

---

## Data Model (PBIP / TMDL)

All Excel queries read from a single Power Query folder parameter: **`pSourceFolder`** (`GST_AI.SemanticModel/definition/expressions.tmdl`). Auto Date/Time is disabled (`__PBI_TimeIntelligenceEnabled = 0`) and replaced with explicit marked Date tables.

**Total:** 22 tables · 126 measures · 6 active one-direction (`* → 1`) relationships · **0 cross-client relationships**.

### Island 1 — Needle India (`NI_*`, FY 2025-26)

| Table | Role / Grain | Source Sheet |
|---|---|---|
| `NI_DimDate` | Marked Date table (`2025-04-01` to `2026-03-31`, 365 days, Apr–Mar fiscal sort) | Generated (DAX) |
| `NI_SalesRegister` | Fact — 1 row per document/tax-rate line (68 rows, 66 distinct `Doc. No.`) | `Sales Register` |
| `NI_SalesReconSummary` | Summary — Books vs GSTR-1 vs GSTR-3B & diffs (5 rows) | `Sales Reconciliation` Table 1 |
| `NI_SalesSlabMix` | Summary — supply-type & GST slab mix (7 rows) | `Sales Reconciliation` Table 2 |
| `NI_GSTReconOpening` | Snapshot — opening ITC balance (1 row) | `GST Reconciliation Sheet` (`R25`) |
| `NI_GSTReconMonthly` | Fact — monthly ITC input, output & non-additive closing balances (12 rows; all money columns formatted as `₹` / `en-IN`) | `GST Reconciliation Sheet` (`R6:R17` + `R26:R37`) |
| `NI_ITCBifurcation` | Fact — supplier-wise non-RCM ITC: Capital Goods (18) + Input G/S (129) = 147 rows | `ITC Bifurcation Sheet` |
| `NI_RCM` | Fact — RCM voucher lines (47 rows, 43 distinct voucher numbers) | `RCM Working Sheet` |
| `NI_RemainingITC` | Fact — unclaimed FY 2025-26 B2B invoices (10 rows) | `Remaining ITC of FY 2025-26` |
| `NI_GapBridge` | Ordered waterfall helper (4 steps: Opening, Input, Output `3B − Busy = −1.69`, Closing) | Generated (DAX) |
| `_Measures_NI` | Measure table (68 measures, incl. scaled `(L)` / `(Cr)` and `(Display)` variants) | Generated (DAX) |

**Relationships:** `NI_SalesRegister[Doc. Date] → NI_DimDate[Date]`, `NI_GSTReconMonthly[Month] → NI_DimDate[Date]`, `NI_RCM[Date] → NI_DimDate[Date]`.

### Island 2 — NITC HR (`NITC_*`, June 2026 / FY 2026-27)

| Table | Role / Grain | Source Sheet |
|---|---|---|
| `NITC_DimDate` | Marked Date table (`2025-12-01` to `2026-06-30`, 212 days; covers `Dec'25–Jun'26` pool + `Jun'26`) | Generated (DAX) |
| `NITC_Outward` | Fact — outward supply lines across `4A`, `EXPWP`, `EXPWOP`, `B2CS`, `Exempt` (75 rows / 70 distinct invoices) | `GST-R1` detail tabs |
| `NITC_HSNSummary` | Summary — HSN-wise outward summary (`9 B2B` + `18 B2C` = 27 rows) | `HSN Wise Summary (B2B/B2C)` |
| `NITC_DocumentsIssued` | Fact — Table 13 document series (68 rows, 4 types) | `Document Issued` |
| `NITC_RCM` | Fact — RCM voucher lines (64 rows, 40 distinct inv. nos.; single deduplicated copy) | `GSTR-3B!RCM Summary` |
| `NITC_GSTR2B` | Fact — GSTR-2B inward documents (641 rows: 605 `B2B`, 30 `B2B-CDNR`, 6 `IMPG`) | `ITC as per GSTR-2B` |
| `NITC_ITCReclaimedDetail` | Fact — prior-period invoices (`Dec'25–May'26`, 82 rows) | `ITC Reclaimed Working` |
| `NITC_ITCReversalTrend` | Fact — monthly reversal/reclaim pool (`Dec'25–Jun'26`, 7 active months) | `ITC Reversal & Reclaimed Workin` |
| `NITC_GSTR3B_Summary` | Summary — statutory Tables `I`, `III`, `IV`, `VII` extract (23 rows) | `GST-R3B` |
| `NITC_PaymentSplit` | 2-row helper — June 2026 GSTR-3B settlement split (`Paid via ITC`, `Paid in Cash`) | Generated (DAX) |
| `_Measures_NITC` | Measure table (58 measures, incl. scaled `(L)` / `(Cr)` and `(Display)` variants) | Generated (DAX) |

**Relationships:** `NITC_Outward[InvoiceDate] → NITC_DimDate[Date]`, `NITC_RCM[InvoiceDate] → NITC_DimDate[Date]`, `NITC_ITCReversalTrend[ReturnMonth] → NITC_DimDate[Date]`.

---

## Key Measures

### Needle India (`_Measures_NI` — 68 measures)
- **Sales:** `NI Total Sales`, `NI Total Tax`, `NI Invoice Value` / `(Display)`, `NI Monthly Sales Chart (L)`, `NI Line Count` (68), `NI Distinct Docs` (66), `NI Slab Taxable` / `(L)`, `NI Slab Total Tax`
- **Reconciliation & Bridge:** `NI Opening Bal Gap` (`+₹ 39,401.89`), `NI Input Gap (Busy - 3B)` (`−₹ 16,095.48`) / `(L)`, `NI Output Gap (Busy - 3B)` (`+₹ 1.69`), `NI Output Bridge Impact` (`−₹ 1.69` — reduces closing gap), `NI Closing Bal Books` / `(L)`, `NI Closing Bal 3B` / `(L)`, `NI Closing Gap` (`+₹ 23,304.72`, non-additive), `NI Gap Bridge Value`, `NI Gap Bridge Waterfall` (steps 1–3 only for native waterfall Total), `NI Recon Books vs GSTR1 IGST Diff` (`−₹ 0.03`)
- **ITC Suppliers, RCM & Pending:** `NI Non-RCM ITC`, `NI CapGoods ITC` / `(Display)`, `NI Input GS ITC` / `(Display)`, `NI Top 10 Supplier ITC (L)`, `NI Purchase Taxable`, `NI Supplier Count`, `NI RCM Taxable`, `NI RCM Tax`, `NI Recon RCM Tax`, `NI RCM Recon Diff`, `NI Pending ITC`, `NI Pending Taxable`, `NI Pending At-Risk ITC`

### NITC HR (`_Measures_NITC` — 58 measures)
- **Outward Sales & HSN/Docs:** `NITC Outward Taxable`, `NITC Outward Tax`, `NITC Outward Share (%)`, `NITC Invoice Count` (70), `NITC EXPWP Taxable` / `(Display)`, `NITC EXPWOP Taxable` / `(Display)`, `NITC EXPWOP Portal Diff` (`₹ 92,106.00`), `NITC Export Net Variance`, `NITC ExpDiff Books`, `NITC ExpDiff Portal`, `NITC Top 6 Buyer Taxable (L)`, `NITC Top 10 HSN Taxable (L)`, `NITC HSN Taxable`, `NITC Total Docs Issued` (1,763), `NITC Cancelled Docs` (22), `NITC Net Docs Issued` (1,741)
- **ITC, GSTR-2B & Reversal Pool:** `NITC 2B Raw Taxable`, `NITC 2B Raw Tax`, `NITC 2B Doc Count` (641), `NITC 3B Gross ITC`, `NITC 3B Reversed ITC`, `NITC 3B Net ITC`, `NITC 3B Reclaimed ITC`, `NITC IRW Reclaimed Tax`, `NITC IRW Reversed Others Tax`, `NITC IRR Closing Bal` (non-additive)
- **Tax Payment & RCM:** `NITC Fwd Tax Payable`, `NITC Paid via ITC`, `NITC Payment Split Amount`, `NITC Payment Split Share (%)`, `NITC RCM Taxable`, `NITC RCM Tax (Exact)`, `NITC RCM Payable (3B)`, `NITC Paid in Cash`, `NITC Interest & Late Fee`

---

## Checks Done (Current Status)

| Check | Status | Details |
|---|---|---|
| Excel formula error audit | **Passed** | All 24 sheets across all 3 source workbooks inspected; **0 formula errors**. |
| Power Query M syntax fixes & live Desktop load | **Passed** | Fixed unquoted `[#"Closing Balance Books"]` / `[#"Closing Balance GSTR-3B"]` (`Invalid identifier.`), `Table.TransformColumnTypes` list nesting in `NI_GSTReconMonthly`, and `List.Combine` / extra `)` in `NITC_GSTR3B_Summary` & `NITC_ITCReversalTrend`. Model opens and refreshes cleanly in Power BI Desktop. |
| Currency format cleanup | **Passed** | All 15 `\$` / `en-US` columns in `NI_GSTReconMonthly` changed to `₹` / `en-IN`. Verified via `INFO.COLUMNS()`: **0 columns** across the model contain `$`. |
| Live refresh, measures & relationships | **Passed** | 22 tables loaded, **126 / 126 measures** in `State = 1` (`ErrorMessage = null`), 6 active single-direction relationships, **0 orphan dates, 0 blank dates**, 0 cross-client links. (`NI Gap Bridge Value` is intentionally `BLANK()` at grand total; `NI Gap Bridge Waterfall` returns steps 1–3 so native waterfall Total = `23,304.72`.) |
| Excel detail-row vs DAX control totals | **Passed** | Every control total recalculated from raw Excel detail rows matched live DAX to the paisa (including `NI Output Bridge Impact = -1.69` → `NI Closing Gap = 23,304.72`, `NI Total Sales = 60,550,600.56`, `NI Non-RCM ITC = 4,772,251.52`, `NI CapGoods ITC = 414,469.16`, `NI Input GS ITC = 4,357,782.36`, `NI Pending Taxable = 64,518.50`, `NI Pending ITC = 11,129.74`, `NI RCM Tax = 120,606.20`, `NI Recon RCM Tax = 96,428.20`, `NI RCM Recon Diff = -24,178.00`, `NITC Outward Taxable = 42,934,965.00`, `NITC EXPWOP Taxable = 23,641,171.00`, `NITC EXPWP Taxable = 10,398,841.00`, `NITC Export Net Variance = 92,106.00`, `NITC 2B Raw Tax = 1,755,526.69`, `NITC 3B Reversed ITC = 5,179.62`, `NITC 3B Net ITC = 1,782,774.50`, `NITC 3B Reclaimed ITC = 27,798.11`, `NITC IRR Closing Bal = 22,649.00`, `NITC Paid via ITC = 1,699,085.00`, `NITC Paid in Cash = 6,234.00`, `NITC Net Docs Issued = 1,741`). |
| PBIR report validation | **Passed (with warnings)** | `powerbi-report-author validate` reported **0 errors**, 4 warnings (1 pre-existing `68px < 76px` dropdown slicer height on `Sales Overview`; 3 `PBIR_SCHEMA_UNREACHABLE` warnings for remote `3.5.0` / `2.2.0` / `2.16.0` schemas). |
| Visual review (live Desktop screenshots) | **Passed (0 scrollbars on 8 pages)** | All **8** redesigned pages (`4` NI + `4` NITC HR) verified at `--scale 2` with **zero scrollbars** and all rows/bars visible (incl. all 10 HSN codes, 5 categories, 6 buyers, 4 EXPWOP rows, 4 Table 13 docs, 10 GSTR-2B suppliers, 5 buckets, 8 Table VII rows, 5 RCM vendors, and 10 tie-out checks). Minor cosmetic truncation/label notes are listed below. Legacy 3 pages render cleanly with collapsed Filters pane and `₹` values in `ITC Reconciliation`. |
| Current screenshots in repo | **Passed** | All 11 current page PNGs in `screenshots/` embedded above. |
| PDF export | **Pending** | PDF export to be added later. |

### Known Minor Cosmetic Polish Items

- `NITC | Sales & Exports`: buyer #3 axis label truncates (`NORTHERN INDIA TRENDS CO...`); `EXPWOP` title wraps `₹)`; 3 subtitles end with `...` (all underlying data and totals are fully visible).
- `NITC | ITC & GSTR-2B`: compact `146px` combo chart hides X-axis month labels (`Dec'25–Jun'26`, shown on hover); `Filing Periods` and `Reclaim Working` titles wrap cleanly onto 2–3 lines; `Reclaim Working` subtitle truncates `22 reclaimed · 6...`.
- `NITC | Tax Payment & Recon`: alternating `#F8FAFC` stripe shapes in the `Cross-Return Tie-Out Summary` card inherit thin theme borders (all text and figures remain sharp and readable).
- Legacy `NITC Sales Mix` bars inherit Needle India teal (`#0F766E`); legacy `Sales Overview` and `ITC Reconciliation` retain their original layouts.

---

## Items Still To Be Verified

Full line-by-line tracking lives in [`DATA_QUALITY_NOTES.md`](DATA_QUALITY_NOTES.md). Raw workbook values are preserved and labeled **`to be verified`** (no unconfirmed causes stated):

- **Needle India (FY 2025-26):**
  - `Sales Reconciliation`: `−₹ 0.03` IGST diff (Books vs GSTR-1/3B); blank CGST/SGST cells on `Inter-State Job Work 5%`.
  - `Sales Register`: `+₹ 7.95` diff (`Invoice Value` vs `Taxable + Tax`); `NDLI/001/25-26` split across 3 tax-rate rows; 6 zero-tax export invoices carrying `Tax Rates = 0.05`.
  - `RCM Working Sheet` vs `GST Reconciliation Sheet`: **`−₹ 24,178.00`** net tax diff (`Anna Naumova` `₹ 24,180.00` IGST present in RCM & Input G/S bifurcation, absent from Recon RCM); Apr/May/Jun/Jul/Aug/Dec/Jan differences; duplicate voucher IDs (`RCM/08`, `RCM/39`, `RCM/41`); no Feb'26 rows.
  - `GST Reconciliation Sheet`: Opening (`+₹ 39,401.89`), Input (`−₹ 16,095.48`), Output (`+₹ 1.69` / bridge `−₹ 1.69`), Closing (`+₹ 23,304.72`) gaps; negative IGST input in `Sep'25`; GSTR-3B output RCM columns (`O:Q`) equal `0`.
  - `ITC Bifurcation Sheet`: `₹ 0.40` CGST/SGST mismatch on `Ambay Sewing Systems`; 6 vendors appearing in both Capital Goods and Input G/S; near-duplicate/typo vendor names kept raw.
  - `Remaining ITC of FY 2025-26`: 4 invoices marked `"Invoice not received"` (`₹ 5,265.00` ITC); header typo `"Statue as on Date"`.
- **NITC HR (June 2026):**
  - `GSTR-1`: `₹ 0.99` diff between section invoice totals and HSN total value (`D51`); summary exempt count `1` vs `3` listed invoices; `EXPWOP` Books–Portal diff of `₹ 92,106.00` (`4` multi-rate invoices, `3` `$ Rate Difference`, `1` `Shipping Charges Difference`); HSN `62044390` at `18%` showing `6.84%` effective tax ratio.
  - `RCM Details` / `RCM Summary`: `GSTR-1` header `"Jun (2025-26)"` vs June 2026 dates; duplicate voucher IDs (`RCM/091`, `RCM/124`); `40` RCM invoices vs `38` payment vouchers in `Document Issued`.
  - `GST-R3B` & `GSTR-2B`: `Table VIII` row label `"December"`; 3 blank supplier names (`07ABBFB5276H1ZG`); `FLYWING CARGO` `2B` RCM-tagged rows (`₹ 32,093.00`) vs `RCM Summary` (`₹ 32,203.00`); `2B` cross-check offset (`−₹ 27,798.11`); `ITC Reversal & Reclaimed Workin` `Jun'26` IGST closing balance (`₹ 17,539` vs `₹ 13,480.15` = `₹ 4,058.85` diff) and hardcoded `ITC Claimed`.

---

## How to Open & Refresh Locally

1. Place the three source Excel workbooks in a local folder (excluded from this repo):
   - `(Needle India) GST-R9 Working Sheet - Copy.xlsx`
   - `GST-R1 (NITC-HR) (Jun'26).xlsx`
   - `GSTR-3B (NITC-HR) (Jun'26).xlsx`
2. Open `GST_AI.pbip` in **Power BI Desktop** (PBIR / TMDL preview supported build).
3. Update the **`pSourceFolder`** Power Query parameter (**Transform data → Edit parameters**) to point to your local folder.
4. Click **Refresh** to populate all import tables and calculate all measures.

---

## Repository Structure

```text
gst-powerbi-dashboard/
├── .gitignore
├── DATA_QUALITY_NOTES.md
├── GST_AI.pbip
├── GST_AI.Report/
│   ├── .platform
│   ├── definition.pbir
│   ├── StaticResources/
│   │   ├── RegisteredResources/GSTAuditTheme-3e8a1b5c.json
│   │   └── SharedResources/BaseThemes/Fluent2-CY26SU12.json
│   └── definition/
├── GST_AI.SemanticModel/
│   ├── .platform
│   ├── definition.pbism
│   ├── diagramLayout.json
│   └── definition/
├── README.md
└── screenshots/
    ├── itc-reconciliation.png
    ├── ni-itc-suppliers.png
    ├── ni-overview.png
    ├── ni-recon-tax-rcm.png
    ├── ni-sales-customers.png
    ├── nitc-itc-gstr2b.png
    ├── nitc-overview.png
    ├── nitc-sales-exports.png
    ├── nitc-sales-mix.png
    ├── nitc-tax-payment-recon.png
    └── sales-overview.png
```
