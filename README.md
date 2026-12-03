# CadetX — Heavy Supplier, Inventory \& Warehouse Analytics

## Week 10 submission: Data Integrity, Ledger Reconciliation, Movement Anomalies, Stock Shrinkage \& Operational Risk Monitoring

Phase 4 (BI, Strategy \& Final Delivery), sprint 1 of 3.

## Team

* Odetunde Olumide Temitope — Data Scientist
* Kukoyi Zainab Omotola — Data Analyst
* Nyong Asuabiat — Data Analyst

## What's in this folder

```
week-10/
├── Week10\_Risk\_Anomaly\_Analytics.ipynb   (full analysis, run end to end, outputs included)
├── README.md
├── SPRINT\_NOTES\_WEEK10.md
└── outputs/
    ├── integrity\_checks.csv
    ├── reconciliation\_summary.csv, reconciliation\_by\_position.csv, reconciliation\_tests.csv, ledger\_exceptions.csv
    ├── anomaly\_base\_rate.csv, anomaly\_flags\_monthly.csv, movement\_size\_profile.csv
    ├── shrinkage\_by\_position.csv, shrinkage\_group\_tests.csv, position\_vs\_ledger.csv
    ├── monitoring\_limits.csv, monitoring\_monthly\_indicators.csv
    ├── risk\_indicator\_group\_tests.csv, supplier\_risk\_exposure.csv, risk\_register.csv
    └── charts/ (5 PNG charts)
```

To re-run the notebook, put `sales\_transactions.csv`, `inventory\_position.csv`, `purchase\_transactions.csv` (Week 2 folder) and `stock\_ledger.csv` (Week 3 folder) in a `data/` folder next to the notebook, or point `DATA\_DIR` at them. In Google Colab the notebook switches automatically to the Drive copies (`Cadex/HEAVY\_SUPPLIERS\_WAREHOUSE PROJECT/week-02/week-02` and `week-3`) and writes outputs to `week-10/outputs` there.

## Ground rules

* Sales are **Delivered** orders only; revenue and cost are ex-GST; currency is INR (1 cr = 10 million). Data runs 2019-01 to 2024-12; the ledger also holds a partial January 2025, which is left out of the monthly work.
* **Stock ledger:** every IN, OUT and ADJUSTMENT movement per product-branch position (180 positions, 237,230 movements). Adjustment quantities are unsigned; the direction is read from the running balance (Week 3), and every balance reconciles with that reading.
* **A finding counts only if it beats chance.** Group differences use the Week 6 rule (p < 0.05 and a best-vs-worst gap of at least 25%). Every anomaly count is shown next to the number noise alone would produce, and patterns must repeat across 2019–2021 and 2022–2024 before they are called real.
* Stock and receipt volumes keep the scale caveat from Weeks 3, 5, 6 and 9 (see Caveats).

## Results

### 1\. Data integrity and error detection

31 rules were tested on 3,452,185 record-tests across sales, purchases, positions and the ledger: **24 pass, 5 show issues, 2 are information only.**

* **Everything that adds up does:** keys are unique, line totals, GST and order totals agree, dates run forwards, received/cancelled statuses match their dates, and the ledger's running balance is continuous in all 237,230 movements with no negative balance.
* **Issues:**

  * All 12,746 cancelled order lines still carry a delivery date, so `delivery\_date` must not be read as a delivery.
  * 2,555 sales lines (2.0%) share an invoice number with another order, so invoice-level joins are unsafe.
  * Adjustment quantities carry no sign (2,454 of 2,454).
  * Recorded stock is 333 times max stock in all 180 positions (the Week 3/5 scale mismatch).
  * The ledger's final balance differs from the position table's `current\_stock` in 14 of 180 positions.
* **Information:** 14.6% of PO lines (22,688) are priced more than 25% from the catalogue cost (−28% to +66%); 1,466 ledger movements are dated January 2025.

### 2\. Ledger reconciliation (three-way match)

Every delivered sales line should leave one OUT movement and every received PO line one IN movement. Lines were matched on document, product and branch.

||Sales → ledger OUT|Purchases → ledger IN|
|-|-|-|
|Source units|1,234,939|22,387,123|
|In the ledger in full|90.0% of units|90.0%|
|**Not in the ledger at all**|**99,125 units (8.0%)**, 9,364 keys|**1,802,480 units (8.1%)**, 11,138 keys|
|Ledger short on quantity|24,216 units (2.0%)|435,404 units (1.9%)|
|Ledger above source|0|0|
|Phantom movements for cancelled documents|1,266 keys, 13,234 units|1,526 keys, 248,556 units|

* Where a movement exists, its date equals the source date for 100.0% of OUT movements and 98.8% of IN movements.
* **The ledger understates stock.** Missing receipts are 2.24 million units against 0.12 million missing issues, so the ledger balance at 2024-12-31 is **2.05 million units (9.7% of net receipts) below** what the documents imply, in all 180 positions.
* **The gap is not concentrated.** Branch, region, product category, year and document size give missing rates of 9–11% of single-line keys; none of 10 comparisons passes the rule (largest gap 18.6%, smallest p = 0.07). It looks like a process or extract problem, not one place.
* `ledger\_exceptions.csv` lists the 28,241 documents (missing, short or phantom) to investigate.

### 3\. Inventory movement anomaly detection

* **Robust z-score on monthly OUT and IN units per position (|z| > 3.5):** 46 and 40 position-months flagged, against 109 ± 8 and 96 ± 7 expected from simulated series with the same mean and spread. **There are no more unusual months than noise alone produces.**
* **Isolation forest** (multivariate, 0.5% flagged by design): 65 position-months, 3 of which are also flagged by the z-score against 0.4 expected by chance (p = 0.009). These 3 months (P028|AHM001 2021-10, P020|CHN001 2022-12, P012|KOL001 2021-01) are the strongest candidates for review, along with the full list in `anomaly\_flags\_monthly.csv`.
* **Movement sizes** sit in hard ranges (IN 20–300, OUT 1–20, ADJUSTMENT 5–50) and are spread evenly across them, so there are no outsize single movements.
* **Persistence:** flags per position in 2019–2021 and 2022–2024 correlate weakly (Spearman 0.15, p = 0.05); only 1 position has 2+ flags in both windows. Unusual months do not concentrate in particular positions.

### 4\. Stock shrinkage detection

* 2,454 adjustments (34 a month, 13.6 per position), 66,990 units, **6.0% of issued units**. Read as losses: 1,227 adjustments, 33,464 units (Rs 50.1 cr at unit cost); as gains: 1,227 adjustments, 33,526 units (Rs 48.6 cr). **Net +62 units.** Exactly half remove stock (p = 1.00).
* **Counts per position follow chance:** variance/mean 1.01 (1.00 = pure chance). The busiest position has 25 adjustments, inside the 22–28 range a random process gives; no position is significant after correcting for 180 positions (corrected p = 0.65).
* **Branch, year and category do not differ:** adjustments per 1,000 movements run 9.7 to 11.7 by branch (p = 0.08), 9.7 to 11.3 by year and 8.8 to 11.7 by category; none passes the rule, and no group's net balance differs from zero after correction. A position's net does not repeat across windows (Spearman −0.08).
* **One watch item:** calendar-month rates run from 8.5 (September) to 12.1 (March) per 1,000 movements (p = 0.001, gap 43%), which passes the numeric rule, but the same months rank similarly in 2019–2021 and 2022–2024 only weakly (Spearman 0.36, p = 0.26), so it is **not confirmed**.
* **Position table vs ledger:** recorded stock is below the ledger balance in 13 positions and above in 1, net −2,728 units (Rs 3.0 cr, 0.014% of stock). It is small, but it is the only place recorded stock is lower than the ledger (`position\_vs\_ledger.csv`).
* The reconciliation gap in section 2 is **not** shrinkage: it runs the other way (the ledger has less stock than documents imply).

### 5\. Operational risk monitoring

Seven monthly indicators were given a normal range (2019–2021 mean ± 3 SD) and monitored through 2022–2024.

|Indicator|Normal range|Average 2019–21|Average 2022–24|Alerts 2022–24|
|-|-|-|-|-|
|Sales orders cancelled (%)|4.8 – 14.2|9.5|10.2|2|
|Purchase lines cancelled (%)|3.8 – 15.7|9.8|10.0|0|
|Receipts later than expected (%)|5.8 – 23.9|14.8|15.2|0|
|Order-to-receipt lead time (days)|16.8 – 19.2|18.0|17.8|1|
|Delivered units not in ledger (%)|5.6 – 10.6|8.1|8.0|0|
|Adjustments per 1,000 movements|1.3 – 19.3|10.3|10.7|0|
|Delivered units (thousand a month)|12.8 – 22.2|17.5|16.9|0|

* **3 alerts in 252 indicator-months** (about 1 expected by chance): sales orders cancelled in June and July 2023 (a spike then a drop) and lead time in March 2022. **No indicator is in alert in the latest three months**, and no indicator's average moved by 25%.
* **Branches and suppliers are alike** on cancellations, late receipts, days late, ledger completeness and adjustments: 8 of 11 comparisons are statistically detectable but the gaps are about 15% or less. **The only comparison that passes the rule is supplier lead time: 10.5 days (SUP0006) to 28.5 days (SUP0005)**, already seen in Week 7 and the source of lead-time variation in Week 9's safety stock.
* Supplier spend is evenly spread: 12.1% to 12.9% each across 8 suppliers.

### 6\. Risk register (`risk\_register.csv`)

Ratings are judgement: High = moves stock or money figures by more than 5% or invalidates a result used elsewhere.

|ID|Risk|Rating|Evidence|
|-|-|-|-|
|R1|Stock ledger omits documented movements|High|8.1% / 8.0% of received / delivered units absent, 2% more short; ledger 2.05 million units below documents|
|R2|Recorded stock cannot be trusted at its scale|High|333× max stock; receipts about 18× issues|
|R3|Ledger movements for cancelled documents|Medium|2,792 movements, 261,790 units|
|R4|Position table differs from the ledger|Low|14 of 180 positions, −2,728 units|
|R5|Late receipts and lead-time variation|Medium|15.1% of lines late; lead time 10.5 to 28.5 days by supplier|
|R6|Purchase prices off the catalogue cost|Medium|above-catalogue lines add Rs 1,017 cr, below subtract Rs 2,458 cr (net −4.6%)|
|R7|Order and invoice record quirks|Medium|12,746 cancelled lines with delivery date; 2,555 shared invoice numbers|
|R8|Stock shrinkage|Low|net +62 units; nothing beats chance|
|R9|Unusual movements|Low|86 flagged months against 205 expected from noise|

## Recommendations

1. **Investigate and close the ledger gap**, starting with `ledger\_exceptions.csv`: ask why about 10% of delivered and received lines have no (or a short) ledger posting, and block postings against cancelled documents.
2. **Run a physical count** on a sample of positions before any decision relies on recorded stock.
3. **Fix the record quirks:** clear `delivery\_date` on cancelled orders, make invoice numbers unique, and store the sign (and a reason) on every adjustment.
4. **Adopt the seven indicators and limits** in `monitoring\_limits.csv` as the standing KPI set, tracking the ledger-gap share until it reaches zero.
5. **Plan around supplier lead time**, the one real operational difference, and review PO pricing against the catalogue cost.
6. Treat shrinkage and anomaly alerts as watch items; the three months flagged by both methods and the calendar-month adjustment tilt are the first things to check.

## Caveats

* **Documents vs ledger.** The reconciliation shows the ledger and the sales and purchase files disagree; it cannot say which side is wrong. If the ledger is right, the documents are overstated, and if the documents are right the ledger understates stock.
* **Scale.** Recorded stock is 333 times max stock and receipts about 18 times sales (Weeks 3, 5, 6, 9); stock volumes here are as recorded and need a physical count.
* **Adjustment direction** is read from the running balance, not stored, and a reason is not recorded, so "loss" and "gain" are an interpretation.
* **Baselines.** The 3-SD limits use 2019–2021; the anomaly baseline simulates negative-binomial series with each position's own mean and spread. Neither assumes a hidden event.
* **Risk ratings** are judgement, not data.

