# Credit Portfolio & Collectibility Monitoring

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-Dashboard-217346?logo=microsoftexcel&logoColor=white)
![Data](https://img.shields.io/badge/Data-Simulated-orange)
![License](https://img.shields.io/badge/License-MIT-green)

An Excel dashboard for monitoring a bank's **loan quality and collectibility**, built on simulated monthly data generated and processed with Python.

![Executive Dashboard](images/dashboard-executive.png)

## Background
Credit risk teams need to spot loans that are starting to deteriorate **before** they become non-performing. With one record per borrower per month, important patterns are easy to miss.

## Objectives
1. Track NPL, Special Mention (Col 2), Loan at Risk, and expected credit loss (ECL / CKPN) every month.
2. Identify the riskiest sectors, segments, and regions.
3. Use collectibility migration as an early-warning signal.
4. Build a collection priority list of the largest NPL borrowers.

## Data
**All data is simulated**, generated with NumPy using a fixed seed, so results are reproducible. It does not belong to any bank.

| Property | Value |
|---|---|
| Rows | 28,800 (1,200 accounts × 24 months, 2024–2025) |
| Regions | Medan, Jakarta, Surabaya, Bandung, Makassar, Palembang |
| Segments | MSME, Consumer, Corporate |

**Data dictionary** (`data/data_kredit_bulanan.csv`)

| Column | Description |
|---|---|
| Periode | Reporting month, e.g. `2025 M12` |
| ID Debitur | Unique borrower ID |
| Wilayah, Sektor, Segmen, Produk | Region, sector, segment, and product |
| Plafon, Baki Debet, Agunan | Credit limit, outstanding balance, collateral (IDR million) |
| DPD | Days past due |
| Kol | Collectibility, "Col" (1–5) |
| Kol Bulan Lalu | Previous month's collectibility (used for the migration matrix) |
| Stage | Stage 1–3 for the provision simulation |
| Suku Bunga % | Interest rate |
| Restrukturisasi | Restructured loan (Ya / Tidak) |

**Collectibility rules:** Col 1 (Current) = 0 days, Col 2 (Special Mention) = 1–90, Col 3 (Substandard) = 91–120, Col 4 (Doubtful) = 121–180, Col 5 (Loss) = over 180 days. NPL = Col 3–5. "Col" appears as `Kol` in the data and dashboard.

## Methodology
1. **Simulation**: Python generates monthly delinquency behaviour with sector-specific risk and seasonality.
2. **Processing**: collectibility, stage, and the final table are derived with pandas.
3. **Dashboard build**: openpyxl writes the data, formulas (`SUMIFS`, `COUNTIFS`, `INDEX-MATCH`, `LARGE`), charts, and formatting.
4. **Provision simulation**: `ECL = EAD × PD × LGD` by stage and segment. PD and LGD are **illustrative** and editable in the `CKPN` sheet.

## Dashboard features
| Sheet | Content |
|---|---|
| Executive | Period, region, and segment filters; 8 KPIs with month-over-month change; 4 charts |
| Risiko | Sector × segment heatmap, regional status, collectibility migration matrix, Top 15 NPL borrowers |
| CKPN | Provision simulation with editable assumptions |
| Insight | Auto-generated findings |
| Data | Full dataset |

> Dashboard labels are in Indonesian.

![Risk Dashboard](images/dashboard-risk.png)

## Key results
December 2025, all regions and segments (simulated data):

- Total loans: **IDR 470.8 billion**
- Gross NPL **4.79%**, net NPL **2.92%**
- Loan at Risk **16.07%**
- Provisions cover **62.2%** of NPL
- **Transportation** is the riskiest sector (NPL 13.3%) and **Bandung** the riskiest region (6.2%)

Recommendations: contact Col 2 borrowers before they pass 90 days past due, tighten new lending in risky sectors, and review provision adequacy.

## How to run
```bash
git clone https://github.com/USERNAME/credit-portfolio-monitoring.git
cd credit-portfolio-monitoring
pip install -r requirements.txt
cd src
python proyek_kredit_pro.py
```
The script overwrites `data/data_kredit_bulanan.csv` and `dashboard/Dashboard_Kredit_Pro.xlsx`. Open the Excel file in Microsoft Excel so all formulas calculate.

Project presentation: [`docs/Portfolio_Credit_Ely_EN.pdf`](docs/Portfolio_Credit_Ely_EN.pdf)

## Folder structure
```
credit-portfolio-monitoring/
├── src/proyek_kredit_pro.py
├── data/data_kredit_bulanan.csv
├── dashboard/Dashboard_Kredit_Pro.xlsx
├── docs/Portfolio_Credit_Ely_EN.pdf
├── images/
├── requirements.txt
└── LICENSE
```

## Limitations
- Data and PD/LGD assumptions are simulated and do not reflect Indonesia's banking sector.
- Collectibility is based on days past due only. Real assessments also consider business prospects and the borrower's financial condition.
- The NPL trend and the sector and region breakdowns use gross NPL. The 5% regulatory threshold applies to net NPL (2.92% in December 2025).
- Filters are dropdowns, not slicers.

## Skills demonstrated
Python (pandas, NumPy, openpyxl) · Advanced Excel (SUMIFS, INDEX-MATCH, Data Validation, Conditional Formatting, charts) · Credit risk analysis (NPL, Loan at Risk, migration, provisioning) · Data visualisation and storytelling

## Author
**Ely Dea Theresia Br Manik** — Bachelor of Science (Mathematics), Universitas Sumatera Utara
[LinkedIn](https://www.linkedin.com/in/elydeatheresia) · [Portfolio](https://portfolioelydeatheresia.netlify.app/) · elydeatheresia@gmail.com
