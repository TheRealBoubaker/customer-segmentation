# 🛍️ Customer Segmentation — RFM + k-means

![python](https://img.shields.io/badge/python-3.14-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-clustering-F7931E)
![pandas](https://img.shields.io/badge/pandas-data-150458)

Group the customers of a real online shop into **4 actionable segments**, then give the marketing team **one clear action per segment**.

## 💼 Business problem

An online gift shop has ~4,300 customers but treats them all the same. The goal: find out **who the best customers are, who is about to leave, and who is already gone**, so marketing budget goes where it matters.

## 📊 Data

**Online Retail** (UCI): ~540,000 real transactions from a UK online gift shop (Dec 2010 – Dec 2011). Not stored in this repo. To download it:

```bash
mkdir -p data
curl -L -o data/online_retail.csv https://raw.githubusercontent.com/databricks/Spark-The-Definitive-Guide/master/data/retail-data/all/online-retail-dataset.csv
```

## 🔍 Approach

| Notebook | What it does |
|---|---|
| [`01_cleaning_rfm.ipynb`](01_cleaning_rfm.ipynb) | Cleaning (cancellations, missing customers, free items) + EDA + **RFM features** |
| [`02_clustering.ipynb`](02_clustering.ipynb) | Log + scaling, choosing k (elbow, silhouette, business sense), **k-means** |
| [`03_segments.ipynb`](03_segments.ipynb) | Automatic **segment naming**, marketing actions, a **reusable model** for new customers |

**RFM** describes each customer with 3 numbers:

- **Recency:** days since the last purchase
- **Frequency:** number of orders
- **Monetary:** total amount spent

## 🏷️ Segments and actions

| Segment | Who they are | Marketing action |
|---|---|---|
| 👑 **Champions** | recent, frequent, big spenders | VIP treatment, early access, loyalty rewards |
| 🌱 **Promising** | recent but not yet regular | welcome series + 2nd-purchase coupon |
| ⚠️ **At risk** | used to buy, going quiet | win-back email + personal offer |
| 😴 **Lost** | long gone, low value | cheap reactivation only |

## 📌 Key findings

- Revenue is **highly concentrated**: the Champions are a minority of customers but bring the largest share of revenue (the 80/20 pattern).
- Strong **seasonality**: sales peak in October–November, before Christmas.
- The UK is by far the main market.

*(Exact figures are in the notebooks.)*

## ⚙️ Reusable model

Part 3 packs **log → scaling → k-means** into one scikit-learn pipeline, saved with `joblib`, so any new customer gets a segment instantly from their R, F and M values.

## 🛠️ Tech stack

Python · pandas · NumPy · scikit-learn (KMeans, Pipeline, FunctionTransformer) · matplotlib · seaborn · Jupyter

## 🚀 Run it

```bash
git clone https://github.com/TheRealBoubaker/customer-segmentation.git
cd customer-segmentation
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Download the data (see above), then run the 3 notebooks in order.

## 👤 Author

**Anis Boubaker**: [GitHub](https://github.com/TheRealBoubaker)