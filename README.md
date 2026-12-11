# Netflix Customer & Content Analytics (RFM, Market Basket, K-Means & MDS)

**An Integrated Study of Customer Value, Content Association, Behavioural Segmentation, and Perceptual Similarity**

An end-to-end marketing analytics project analyzing `10,000` Netflix subscribers and `~99,336` viewing-session transactions across `~1,000` titles and `19` genres, connecting customer lifetime value, cross-genre affinity, behavioral segmentation, and content similarity into one unified framework.

## Analytical Framework

```text
Customer Value (RFM)  →  Content Association (MBA)  →  Behavioral Segmentation (K-Means)  →  Similarity Structure (MDS)
```

1. **RFM Analysis:** Scored all `10,000` customers on Recency, Frequency, and Monthly Spend (`1–5` scales; composite score `3–15`, mean `9.17`).
2. **Market Basket Analysis:** Computed 2-way and 3-way genre lift across `99,336` watch transactions (`19` genres).
3. **K-Means Clustering (JMP):** Clustered `10,000` user profiles on standardized session frequency, mean watch duration, mean progress percentage, completion rate, and download rate across `K = 2..7`.
4. **Multidimensional Scaling (JMP):** Mapped `1,000` movie behavioral profiles into 2D space with Shepard diagram validation.

## Key Findings

- **RFM Segmentation (`10,000` customers):**
  - **Champions:** `1,944` (`19.44%`)
  - **Regular Viewers:** `4,033` (`40.33%`)
  - **At-Risk Viewers:** `3,187` (`31.87%`)
  - **Low-Engagement Viewers:** `836` (`8.36%`)
  - Over `40.23%` of customers sit in At-Risk or Low-Engagement tiers, highlighting significant retention exposure.
- **Market Basket Analysis:** Strongest actionable 2-way genre lifts are **Music + Western** (`lift 1.51`), **Sport + War** (`lift 1.48`), and **Biography + History** (`lift 1.45`), confirmed stable across days of the week via 3-way lift.
- **K-Means (`K = 4`, optimal CCC = `-24.353`):** Segments separate primarily on **viewing frequency**, **watch duration**, and **download behavior**, while completion rates remain similar across clusters.
- **MDS Similarity Map:** Behavioral profiles form a dense, continuous spectrum rather than isolated islands — showing that the 4 K-Means clusters represent practical managerial partitions of continuous behavior.

## Tools Used

- **JMP** (K-Means Clustering, Cubic Clustering Criterion selection, Biplot, Multidimensional Scaling)
- **Microsoft Excel** (RFM scoring & Market Basket 2-way/3-way lift tables)

## Repository Structure

```text
marketing-analytics-rfm-mba/
├── analysis/
│   └── jmp/
│       ├── K means.jrp                   # JMP K-Means clustering (K = 2..7)
│       └── MDS.jrp                       # JMP Multidimensional Scaling on movie profiles
├── data/
│   ├── Market Basket Analysis.xlsx       # 2-way and 3-way genre lift matrices
│   └── RFM.csv                           # Customer-level RFM scores & segments (10,000 users)
└── report/
    └── Group 4_Final Project_Div B.docx  # Full integrated analytics report
```
