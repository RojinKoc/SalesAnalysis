# 📊 Online Retail Sales Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RojinKoc/SalesAnalysis/blob/main/SalesAnalysis.ipynb)

An end-to-end exploratory data analysis of a UK-based online retailer's transactions. The analysis answers typical business intelligence questions: **what sells, where, when, and to whom.**

## Dataset
[Online Retail Dataset (Kaggle)](https://www.kaggle.com/datasets/ulrikthygepedersen/online-retail-dataset). After cleaning, it has **531,285 transactions** with 8 columns (invoice, product, quantity, date, unit price, customer, country).

## What's inside
| Step | Details |
|---|---|
| **Data cleaning** | Handle missing customer IDs without dropping sales rows; filter out cancellations and returns (negative quantities) |
| **Feature engineering** | `TotalPrice = Quantity × UnitPrice` revenue metric |
| **Product & country analysis** | Top products by units and by revenue; top countries by revenue |
| **Time series** | Month-over-month revenue trend |
| **Customer segmentation** | Most valuable customers by purchase frequency (invoice count) and total spend |
| **Pivot analysis** | Monthly revenue matrix for the top 3 countries |

## Key findings
- The **United Kingdom** dominates with about £9.0M in revenue. It is followed, far behind, by the Netherlands (£285K), Ireland (£283K), Germany (£229K) and France (£210K).

## Run
```bash
pip install pandas matplotlib seaborn
jupyter notebook SalesAnalysis.ipynb
```
Or click **Open in Colab** above. Download the dataset from Kaggle and place `online_retail.csv` next to the notebook.

## Tech
Python · pandas · Matplotlib · Seaborn · Google Colab
