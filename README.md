# Amazon Sales Analysis

This project analyzes the Amazon India sales report to identify revenue trends, leading products,
and geographic demand, and to compare shipping outcomes, promotions, and recorded prices.
It closes with four dashboards, business recommendations, and checks that reconcile the figures
to the underlying order lines and unique orders.

## Dataset

[AmazonSaleReport.csv](data/AmazonSaleReport.csv) contains 128,975 order lines and 24 source columns
from March 31 through June 29, 2022. It records order IDs and dates, product variants and quantities,
line amounts and currency, shipping destinations, fulfilment and courier statuses, service levels,
promotion IDs, and a B2B flag. Removing six exact duplicate lines leaves 128,969 lines and
120,378 unique orders.

Sales metrics use lines marked `Shipped` or `Shipped - Delivered to Buyer` with positive quantity
and a recorded INR amount, including recorded zero amounts. Revenue is the sum of those amounts.
An order enters the sales metrics once when it has at least one eligible line. Operations metrics
use all cleaned orders, count each `Order ID` once, and use all orders in the relevant group as the
rate denominator.

## Project structure

- [main.ipynb](main.ipynb) contains the analysis, dashboards, executive summary, and validation.
- [doc.ipynb](doc.ipynb) provides a field reference and the original business questions.
- [data/AmazonSaleReport.csv](data/AmazonSaleReport.csv) is the input dataset.
- [LICENSE](LICENSE) contains the project license.

## Run the notebook

From the repository root, create a virtual environment with Python 3.13 and install the notebook
interface and analysis dependencies. The notebook was verified with Python 3.13.17, NumPy 2.5.5,
pandas 3.1.2, Matplotlib 3.11.2, seaborn 0.13.2, SciPy 1.18.1, and tabulate 0.10.0. Jinja2 supports
the styled pandas tables.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab ipykernel jinja2 \
  numpy==2.5.5 pandas==3.1.2 matplotlib==3.11.2 seaborn==0.13.2 \
  scipy==1.18.1 tabulate==0.10.0
python -m jupyterlab
```

Open `main.ipynb` in JupyterLab, select the Python 3 kernel from the virtual environment, and choose
**Restart Kernel and Run All Cells**. Keep the CSV at `data/AmazonSaleReport.csv` relative to the notebook.
The last cell lists the reconciliation results and raises an error if any check fails.

## Analysis stages

| Stage | Coverage |
| --- | --- |
| 1. Data preparation | Audit missing values, remove exact duplicates, parse dates, and define sales eligibility. |
| 2. Sales performance | Compute revenue, units, orders, and average order value. Compare complete months and rank days by revenue. |
| 3. Products | Rank SKUs, categories, styles, and sizes, and identify low-selling SKUs. |
| 4. Customers and markets | Compare shipping destinations, regional order values, and B2B and B2C shares. |
| 5. Order status | Summarize unique order outcomes, courier status, cancellations, and returns. |
| 6. Shipping and fulfilment | Compare Amazon and Merchant and examine service-level volumes and outcomes. |
| 7. Promotions | Compare orders with and without a recorded promotion and rank promotion IDs. |
| 8. Pricing | Describe order values and estimated unit prices, review outliers, and examine the association between price and volume. |
| 9. Advanced analysis | Score SKUs, segment eligible orders, and backtest seven-day aggregate forecasts. |
| 10. Final delivery | Present the sales, product, market, and operations dashboards, summarize findings, and reconcile totals. |

## Key findings

- **Sales.** Eligible lines recorded **INR 68,972,435** from **99,277 orders** and **106,734 units**,
  averaging **INR 694.75** per order. Revenue fell **8.59%** from April to May. May 4 was the top day at
  **INR 1,094,989**.
- **Products.** **JNE3797-KR-L** led by units (598) and by the weighted SKU score. **J0230-SKD-M**
  led by revenue (INR 478,587). **Set** accounted for **49.84%** of eligible revenue, and **M**
  was the top size (18,580 units).
- **Market.** Bengaluru led city order volume (10,644), and Maharashtra led state revenue
  (INR 11,877,753). B2B represented **0.72% of eligible orders** and **0.79% of eligible revenue**.
- **Operations.** Of 120,378 cleaned orders, **82.57%** were shipped or delivered, **14.28%** were
  cancelled, and **1.54%** were returned to the seller. The largest cancellation groups were Amazon
  Expedited (10,756 orders) and Merchant Standard (6,382 orders).
- **Promotions and pricing.** Average eligible order value was **INR 732.88** with a recorded promotion
  and **INR 605.53** without one. Median recorded SKU price and units sold had a weak positive rank
  association (Spearman ρ = 0.184).
- **Forecasting.** The last-same-weekday baseline had the lowest error over 28 holdout days, with
  **16.64% revenue WAPE** and **17.23% unit WAPE** (weighted absolute percentage error).

## Limitations

- March covers **1 of 31 days** and June covers **29 of 30 days**. The two complete months are
  insufficient to estimate seasonality. The forecast excludes the unusually low first and last
  report days, and the seven days after the report have no observed outcomes in the CSV. The median
  SKU has only five active weeks.
- Shipment status is a proxy for completion. Explicit delivery status appears only for Merchant
  orders. The report lacks dispatch and delivery timestamps and cancellation reasons, and service
  comparisons reflect the fulfilment mix. All Expedited orders were fulfilled by Amazon.
- Shipping destination describes orders. Customer IDs are unavailable, and 19 eligible orders lack
  a city or state. Those orders still contribute to overall sales and customer-type totals.
- The report lacks list prices, discount amounts, promotion assignment timing, inventory records,
  and costs. Recorded line amounts support descriptive comparisons. Estimating promotion lift,
  price sensitivity, unmet demand, or profit requires additional data.
