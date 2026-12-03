# Sprint Notes — Week 10

## Team

- Odetunde Olumide Temitope — Data Scientist
- Kukoyi Zainab Omotola — Data Analyst
- Nyong Asuabiat — Data Analyst

**Scrum Master this week:** _(to be filled in by the team)_

**Sprint scope:** Data Integrity & Error Detection, Inventory Movement Anomaly Detection, Stock Shrinkage Detection, Operational Risk Monitoring

## What was completed

- Built `Week10_Risk_Anomaly_Analytics.ipynb`, run end to end, producing 16 result tables and five charts.
- Tested 31 integrity rules on 3.45 million record-tests across sales, purchases, positions and the ledger.
- Matched the stock ledger to sales and purchase documents line by line, and listed 28,241 exception documents.
- Ran two anomaly methods (robust z-score, isolation forest) against a simulated chance baseline, and tested whether flags repeat.
- Measured adjustments as a shrinkage signal by position, branch, year, category and month, with persistence checks.
- Built seven monitoring indicators with control limits, branch and supplier scorecards, and a nine-item risk register.

## Decisions made

- The ledger is compared with documents at (document, product, branch) level with quantities summed, because one document can hold a product on several lines.
- Every anomaly count is compared with a chance baseline, and a pattern is called real only if it passes the Week 6 rule and repeats across 2019–2021 and 2022–2024.
- Adjustment direction is read from the running balance (Week 3), and gains and losses are reported separately.
- Normal ranges for monitoring are the 2019–2021 mean ± 3 SD, applied to 2022–2024.
- Risk ratings are judgement and are labelled as such.
- Reconciliation tests use single-line keys only, so a key made of several lines does not look better for mechanical reasons.

## Findings

- 24 of 31 integrity rules pass; the issues are cross-file (cancelled orders keep a delivery date, 2,555 shared invoice numbers, unsigned adjustments, stock at 333× max stock).
- The ledger omits 8.0% of delivered units and 8.1% of received units, with a further 2% short; it is 2.05 million units (9.7% of net receipts) below what the documents imply, evenly across branches, products and years.
- No shrinkage pattern: 2,454 adjustments net to +62 units, 50% losses and 50% gains, and counts per position follow chance.
- No more unusual months than noise (86 flagged against about 205 expected); 3 months flagged by both methods are worth review.
- Operations are broadly stable: 3 alerts in 252 indicator-months and none in the latest three months. The only real difference between branches or suppliers is supplier lead time (10.5 to 28.5 days).
- Purchase prices do not follow the catalogue cost (−28% to +66%).

## Open items

- Who owns the ledger posting process, and why do about 10% of delivered and received lines have no posting? The data cannot say whether the ledger or the documents are wrong.
- A physical stock count is still needed; recorded stock is 333× max stock.
- Adjustments carry no sign or reason; the calendar-month tilt in adjustment rates (March highest, September lowest) needs more data to confirm.
- Catalogue unit cost versus PO price: refresh the catalogue or control purchase pricing.
- Confirm whether cancelled orders should keep a delivery date and why invoice numbers repeat across orders.

## Next steps

Week 11: Business Intelligence & Visualisation (dashboards for product, inventory, warehouse, supplier and customer performance, and a KPI framework design), reusing the indicators and limits from this week. Week 12: strategy recommendations and the final presentation.
