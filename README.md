# Global Bike Finance Cockpit: SAP S/4HANA × SAC in Power BI

A Power BI project (PBIP / TMDL) that models financial data the way **SAP S/4HANA** (Universal Journal, ACDOCA) and **SAP Analytics Cloud** planning models do. It reports **P&L, Budget vs Actual vs Forecast and multi-currency results** in an SAP Fiori-style theme.

The data is synthetic, for the demo company "Global Bike". It covers FY2025–FY2026: Actuals run to Nov 2026, Budget covers both years and Forecast covers 2026.

![P&L Overview](docs/screenshots/pl-overview.png)

[SAP_SAC_Finance.pdf](https://github.com/user-attachments/files/36202469/SAP_SAC_Finance.2.pdf)


## What it shows
| Page | Content |
|---|---|
| **P&L Overview** | KPI tiles (Net Revenue, Gross Margin %, EBIT, EBIT Margin %, YTD variance), Net Revenue Actual vs Budget with GM %, a P&L bridge to EBIT, and a P&L matrix by account |
| **Plan vs Actual** | EBIT by company code, an Actual / Budget / Forecast trend, OPEX by cost center, and EBIT by version and quarter |
| **Product & Customer** | Revenue and margin by product group and customer group, with material and customer tables |
| **Time Intelligence** | MTD, QTD and YTD KPI tiles as of the last closed month, prior-year and budget comparisons with green ▲ / red ▼ gain-loss indicators, a cumulative YTD vs prior year and budget chart, and a monthly MTD / MoM / YoY matrix |

| Plan vs Actual | Product & Customer |
|---|---|
| ![Plan vs Actual](docs/screenshots/plan-vs-actual.png) | ![Product & Customer](docs/screenshots/product-customer.png) |

## Skills demonstrated
- **SAP finance data modelling:** a star schema built on ACDOCA fields (RACCT, RBUKRS, PRCTR, RCNTR, MATNR, KUNNR), with local currency (HSL), group currency (KSL) and quantity (MSL).
- **SAC planning concepts:** Version (Actual / Budget / Forecast), an Account dimension with `accType` sign handling and a parent-child hierarchy (PL_TOTAL → REV / COGS / OPEX → GL account), and a flat-file export in SAC import format.
- **DAX:** version measures, Actual vs Budget variance (absolute and %), a YTD variance limited to closed periods, and Gross Margin %, EBIT and EBIT Margin %.
- **Time intelligence:** MTD, QTD, YTD, prior month, prior year, MoM % and YoY % for Net Revenue, Gross Margin, EBIT and Quantity, anchored to the last closed period in the current selection. Growth and variance measures carry ▲ / ▼ format strings, and colour measures drive green / red conditional formatting.
- **Multi-currency:** four company codes (DE EUR, US USD, ZA ZAR, GB GBP), translated to EUR.
- **Power BI as code:** the project is saved as PBIP / TMDL, so changes show up as readable diffs in git, with a parameterised data source.
- **Report design:** a custom Fiori-inspired JSON theme, a shell-bar header, a filter bar and a tile layout.

## Data model
| SAC dimension | Type | Table | SAP field | Notes |
|---|---|---|---|---|
| Version | Version | DimVersion | — | `public.Actual`, `public.Budget`, `public.Forecast` |
| Date | Date (month) | DimDate | FISCYEARPER | Fiscal year variant K4. `IsClosedPeriod` marks months with Actuals loaded |
| Account | Account | DimAccount | RACCT (YCOA) | `accType` INC/EXP, PL_TOTAL hierarchy |
| Entity | Organization | DimCompanyCode | RBUKRS | 1010 DE, 1710 US, 2910 ZA, 3310 GB, with FX to EUR |
| ProfitCenter | Generic | DimProfitCenter | PRCTR | Segment attribute |
| CostCenter | Generic | DimCostCenter | RCNTR | Functional area attribute |
| Product | Generic | DimProduct | MATNR | Product group, list price |
| Customer | Generic | DimCustomer | KUNNR | Customer group, country |

**FactFinance** stores amounts unsigned, the way SAC does. Each account's `SignFactor` (INC +1, EXP −1) is applied the way SAC aggregates by accType, so the hierarchy rolls up to EBIT. `Data/SAC_Import_FactFinance.csv` holds the same data as a flat file for import into an SAC planning model; unassigned members are written as `#`.

## Run it
1. Clone the repo, or download it as a ZIP and extract it.
2. In Power BI Desktop, go to **File → Options → Preview features** and turn on *Power BI Project (.pbip) save option* and *TMDL format*.
3. Open `SAP_SAC_Finance.pbip`.
4. Go to **Transform data → Edit parameters**, set **DataFolder** to the full path of this repo's `Data` folder, then click **Refresh**. The default is `C:\SAP_SAC_Finance\Data`.

## Repository layout
```
Data/                              CSV source data (dimensions, fact table, SAC import file)
SAP_SAC_Finance.SemanticModel/     Tables, measures and relationships (TMDL)
SAP_SAC_Finance.Report/            Report pages, Fiori theme and logo
docs/screenshots/                  Report screenshots
```
