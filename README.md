# Amazon Sales Analysis

This project analyzes recorded Amazon India sales to identify revenue trends, leading products,
and geographic concentration. It also compares shipment outcomes, promotion groups, and recorded
prices, and evaluates two exploratory seven-day forecasting baselines. Four dashboards summarize
sales, products, markets, and operations.

## Dataset and methodology

[AmazonSaleReport.csv](data/AmazonSaleReport.csv) contains 128,975 order lines and 24 source columns
from March 31 through June 29, 2022. It includes order IDs and dates, product variants, quantities,
amounts and currencies, shipping destinations, fulfilment and courier statuses, service levels,
promotion IDs, and a B2B flag.

- **Deduplication.** Keep the first row when every source field except the export row number
  matches. This removes six lines and leaves 128,969 lines and 120,378 unique orders. The report
  has no order-line key, so this rule may collapse genuinely identical lines and retains near-duplicates.
- **Sales.** Include lines with status `Shipped` or `Shipped - Delivered to Buyer`, positive quantity,
  and a recorded INR amount. Sum `Amount` once per line and count each eligible order ID once.
  Matching unit amounts across quantities supports treating `Amount` as a line total. The
  report provides no transaction specification for taxes, discounts, refunds, or settlement.
- **Zero and negative amounts.** The sales rule includes recorded zero amounts and would retain
  signed negative amounts. The source has no negative amounts. The AOV sensitivity calculation
  drops orders with a zero summed eligible amount. Unit-price estimates use `Amount / Qty` on
  positive-amount eligible lines and exclude 2,234 zero-amount lines and zero negative lines.
- **Operations.** Count each cleaned order ID once. Overall shipment, cancellation, return, and
  explicit delivery rates divide by all cleaned orders. Group rates use all orders in their group.
  Compare the recorded shipment proxy with a version that also requires courier `Shipped`.
- **Geography and promotions.** Geographic rankings require a resolved destination at the level
  being ranked. Overall totals include missing destinations. Promotion groups use the full
  eligible baskets of orders with any recorded promotion ID. Campaign rankings split a tagged
  line's eligible amount equally among its distinct IDs.

## Project structure

- [main.ipynb](main.ipynb) contains all ten stages, four dashboards, findings, and reconciliation checks.
- [report/](report/) contains the exported charts and dashboards.
- [data/AmazonSaleReport.csv](data/AmazonSaleReport.csv) is the input dataset.
- [LICENSE](LICENSE) contains the project license.

## Run the notebook

From the repository root, create a virtual environment with Python 3.13. The saved execution
used Python 3.13.17 and the pinned analysis libraries below. SciPy supports pandas' Spearman
correlations, and Jinja2 supports styled tables.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab ipykernel==7.4.0 nbconvert==7.18.0 jinja2==3.1.6 \
  numpy==2.5.5 pandas==3.1.2 matplotlib==3.11.2 scipy==1.18.1
python -m jupyterlab
```

Open `main.ipynb`, select the Python kernel from the virtual environment, and choose **Restart Kernel
and Run All Cells**. Keep the input CSV at `data/AmazonSaleReport.csv` relative to the notebook.
For a clean headless run that refreshes the saved outputs, use
`python -m nbconvert --to notebook --execute --inplace main.ipynb`. The final cell raises an error if
a reconciliation fails.

CSV SHA-256 for the saved results

`ac9a366da5f3af418831fa53da9eebfc3b3838803e3774eec97dbcb291441beb`

## Analysis stages

| Stage | Coverage |
| --- | --- |
| 1. Data preparation | Audit missing values, remove exact duplicates, parse dates, and define sales eligibility. |
| 2. Sales performance | Compute revenue, units, orders, and AOV with and without zero-value orders. Compare complete months and rank days by revenue. |
| 3. Products | Rank SKUs by units, revenue, and distinct orders, and compare categories, styles, and sizes. |
| 4. Customers and markets | Audit destination labels and compare eligible order volume, average order values, and B2B and B2C shares. |
| 5. Order status | Reconcile order and courier statuses, and compare shipment proxies with explicit delivery records. |
| 6. Shipping and fulfilment | Compare Amazon and Merchant and examine service-level volumes and outcomes. |
| 7. Promotions | Compare promotion groups by fulfilment, rank campaign IDs, and reconcile allocated revenue. |
| 8. Pricing | Check the line-total assumption, estimate unit prices, flag category outliers for review, and measure rank association. |
| 9. Advanced analysis | Score SKUs, profile order segments, and compare two seven-day baselines in a chronological backtest. |
| 10. Final delivery | Present four dashboards, summarize business recommendations, and reconcile totals. |

## Key findings

- **Sales.** Eligible lines recorded **INR 68,972,435** from **99,277 orders** and **106,734 units**.
  AOV was **INR 694.75**, or **INR 710.74** after excluding **2,234** zero-value orders.
  Revenue fell **8.59%** from April to May. May 4 led at **INR 1,094,989**.
- **Products.** **JNE3797-KR-L** led by units (598), distinct orders (597), and weighted SKU
  score. **J0230-SKD-M** led by revenue (INR 478,587). **Set** contributed **49.84%** of revenue,
  and **M** was the top size (18,580 units). Review in-stock history and listing exposure before
  acting on low observed sales.
- **Market.** Bengaluru led city order volume (10,644) and Maharashtra led state revenue
  (INR 11,877,753). B2B represented **714 eligible orders (0.72%)** and **0.79%** of revenue.
  Consider a small B2B reorder-outreach pilot in Maharashtra, which recorded **164 orders**,
  including **92** middle-value baskets.
- **Operations.** The shipment-status proxy covers **99,392 orders (82.57%)**. Requiring courier
  `Shipped` gives **99,193 (82.40%)**. Explicit delivery appears on **26,566 orders (22.07%)**,
  all Merchant fulfilled. The cancellation rate was **14.28%** and the completed return-to-seller
  rate was **1.54%**. Start cancellation review with Amazon Expedited (10,756 cancellations)
  and Merchant Standard (6,382).
- **Promotions and pricing.** AOV was **INR 732.88** with a recorded promotion and **INR 605.53**
  without one. Campaigns were allocated **INR 50,957,179** of the **INR 50,972,532** from promoted
  orders. The **INR 15,353** difference comes from 19 untagged eligible lines across 10 promoted
  orders. Median unit price and units sold on positive-amount lines had a weak positive rank
  association (Spearman ρ = 0.184).
- **Forecasting.** Over the same 28 model-selection days, last-same-weekday WAPE was
  **16.64% for revenue** and **17.23% for units**, versus **16.73%** and **17.41%** for the
  trailing seven-day mean. A one-day gap precedes each validation week. An independent score is unavailable.

## Limitations

- March covers **1 of 31 days** and June **29 of 30 days**. April and May are the only complete
  months. The aggregate forecast excludes the unusually low first and last report days. A typical
  SKU has five active weeks. June 30–July 6 has no observed outcomes in the CSV. Order dates set
  the chronological split, and the export lacks historical status snapshots to establish when
  eligible totals would have been known.
- Order and courier statuses have different coverage across fulfilment methods. The report lacks
  dispatch and delivery timestamps and cancellation reasons. All Expedited orders were Amazon
  fulfilled, so pooled service comparisons reflect that mix.
- Geography is the shipping destination. Customer IDs are unavailable. **19 eligible orders**
  with **INR 15,012** lack a city or state and remain in overall totals. The unresolved `APO` state
  label affects one cancelled order and zero eligible revenue.
- Promotion effects, pricing response, unmet demand, and profit require additional evidence.
  Collect promotion assignment and costs, price histories, inventory and listing exposure, and
  product costs before making decisions that depend on those measures.
