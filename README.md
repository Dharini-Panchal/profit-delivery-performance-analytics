# Profit & Delivery Performance Analytics

End-to-end business, finance, and operations (MIS) reporting project:
Where is profit leaking, where are deliveries failing, and which
segments, categories and markets should management grow or fix?

**Status:** In progress (started 26 Dec 2026)

## Tools
Python (pandas) for cleaning and EDA · MySQL star schema and analysis ·
Excel monthly MIS pack · Power BI dashboard with DAX measures

## Business questions
1. How are revenue, profit, and margin trending month over month?
2. Which categories, markets and segments make or lose money?
3. How do discounts affect profit margin?
4. Where and why are deliveries late?
5. What should management do next, and what is it worth?

## Data
DataCo Smart Supply Chain dataset (Kaggle). See `data/README.md`
for source and download steps. Raw data is not committed to this repo.

## Key findings
_To be added with evidence after analysis (Day 12)._

## Dashboard
_Screenshots to be added (Day 11)._

## How to reproduce
_To be completed as each stage is built._

## Limitations
_To be documented honestly (Day 12)._
Also create data/README.md:
# Data source
Dataset: DataCo Smart Supply Chain for Big Data Analysis (Kaggle)
Link: https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis

Download steps:
1. Create a free Kaggle account and sign in.
2. Open the link above and click Download.
3. Unzip and place `DataCoSupplyChainDataset.csv` in `data/raw/`.
4. Do not edit the raw file. All cleaning happens in Python.

Note: customer email/password-type fields exist in the raw file.
They are dropped at ingestion and never committed to this repo.
