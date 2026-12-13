# Amazon.in Order Amount Analysis

How much does a typical single-unit clothing order line show, and how well do common distributions describe the amounts? This Probability II team project examines Amazon.in records from 31 March to 29 June 2022.

**Python · Jupyter · pandas · NumPy · SciPy · Matplotlib**

[Analysis notebook](Product_Price_analysis.ipynb) · [Report](Report.pdf) · [Slides](Amazon_Final_Speaker_Order.pptx) · [Original data source](https://www.kaggle.com/datasets/thedevastator/unlock-profits-with-e-commerce-sales-data)

![Histogram of Amazon.in order-line amounts with the mean to the right of the median](docs/results.png)

## Findings

The median recorded amount was **₹618**. A long upper tail pulled the mean up to **₹661.06**, a difference of ₹43.06. We kept the 3,524 high values flagged by the IQR rule because a high amount alone does not establish a data error.

| Selection step | Order lines |
| --- | ---: |
| Source records | 128,975 |
| Numeric, non-missing amount | 121,180 |
| Quantity of one and positive amount | 113,322 |

These observations cover 105,659 distinct order IDs. The analysis includes cancelled lines and measures the amount recorded on each eligible line. It cannot establish realized revenue or the average price across unique products.

We compared normal, Student’s t and scaled chi-squared fits. The 95% t interval for the mean was **₹659.52–₹662.61** under the sampling and independence assumptions. Repeated order IDs can introduce dependence between lines, and the original sampling method is undocumented.

## Reproduce the analysis

Use a Python environment in the repository root. The data is stored as a gzip archive. Extract it before running the notebook, which expects the CSV beside it.

```bash
python -m pip install jupyterlab pandas numpy scipy matplotlib
python -c "import gzip, shutil; src=gzip.open('Amazon Sale Report.csv.gz','rb'); dst=open('Amazon Sale Report.csv','xb'); shutil.copyfileobj(src,dst); dst.close(); src.close()"
python -m jupyter lab Product_Price_analysis.ipynb
```

Skip extraction if the CSV already exists. Run all cells in order and check that the first filtering step ends with 113,322 observations.

## My contribution

I worked with the team on filtering the order lines, comparing distribution fits and interpreting the confidence interval. I also documented how repeated orders and cancelled lines affect what the results can tell us.
