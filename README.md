# Board Games Data Science Projects

Two data science projects exploring and clustering the [BoardGameGeek (BGG) dataset](https://www.kaggle.com/datasets/andrewmvd/board-games) (`20,343` board games, `14` features).

## Repository Structure

```text
.
├── ep1-board-games/
│   ├── DataScienceEP1.ipynb    # Exploratory Data Analysis (EDA)
│   └── bgg_dataset.csv
└── ep2-clustering/
    ├── cluster-analysis.ipynb  # Unsupervised Clustering & Evaluation
    └── bgg_dataset.csv
```

---

## 1. Exploratory Data Analysis (`ep1-board-games`)

**Core Idea:** Perform a reproducible data audit and exploratory analysis on the BGG catalog to answer four structured questions while separating observed evidence from inference.

**Key Achievements & Findings:**
- **Data Audit & Cleaning:** Inspected `20,343` rows, removed `16` incomplete entries missing IDs and metadata (`20,327` remaining), standardized comma-formatted floats (`Rating Average`, `Complexity Average`), and verified extreme values as legitimate records (e.g., *Senet* from `3500 BCE`, *The Campaign for North Africa* at `60,000` min play time).
- **Genre & Era Patterns:** Wargames and Strategy Games achieve the highest average ratings (`~6.8–7.2`), compared to Children's and Party Games (`~5.5–6.0`). Post-2000 releases show a higher median rating (`~6.5`) than pre-2000 titles (`~6.0`).
- **Relationships:** Play time and rating volume show a weak-to-moderate positive correlation with ratings, whereas title length has virtually no correlation with ownership or user activity.

---

## 2. Cluster Analysis (`ep2-clustering`)

**Core Idea:** Compare candidate feature pairs, standardize `Rating Average` vs. `Complexity Average`, and evaluate three `scikit-learn` clustering algorithms with different distance/density assumptions.

**Key Achievements & Findings:**
- **Segmentation:** **K-Means (`k=3`)** and **Agglomerative Clustering (`n=3`, Manhattan distance)** partitioned the space into interpretable groups (casual low-complexity games, well-rated family games, and high-complexity enthusiast games), while **DBSCAN (`eps=0.3`)** identified one main dense continuum plus outer outliers as noise.
- **Cluster Evaluation:**
  | Method | Silhouette Score | Davies-Bouldin Index |
  | :--- | :---: | :---: |
  | K-Means (`k=3`) | `0.347` | `0.959` |
  | Agglomerative (`n=3`) | `0.248` | `1.017` |
  | DBSCAN (`eps=0.3`) | `N/A` (1 cluster) | `N/A` (1 cluster) |
- **Takeaway:** Moderate validation scores confirm that board game ratings and complexity form a continuous dense distribution rather than naturally isolated clusters.

---

## Running Locally

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```
