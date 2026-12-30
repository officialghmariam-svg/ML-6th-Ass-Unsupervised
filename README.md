# Unsupervised Learning: K-Means with 5 Optimizers + Hierarchical and DBSCAN

Clustering **581,012** patches of forest land with **K-Means written from scratch** and trained with **5 optimizers**,
measuring the quality with the **Silhouette score**, and comparing K-Means with **Hierarchical clustering (AGNES)** and **DBSCAN**.

## Dataset
[Covertype](https://archive.ics.uci.edu/dataset/31/covertype) from the UCI Machine Learning Repository (`covtype.data.gz`).

| Property | Value |
|---|---|
| Samples | 581,012 patches of forest (30 x 30 m) in Colorado |
| Features used | 10 numeric: Elevation, Aspect, Slope, distances to water / roads / fire points, Hillshade at 9 am, noon and 3 pm |
| Labels | 7 forest types, **not used for clustering** (only to interpret the clusters at the end) |
| Missing values | none |

## Repository structure
```
├── data/
│   └── covtype.data.gz
├── notebooks/
│   ├── 1_kmeans_gradient_descent.ipynb              # K-Means + Batch GD (+ choosing k)
│   ├── 2_kmeans_sgd.ipynb                           # K-Means + SGD
│   ├── 3_kmeans_mini_batch_gd.ipynb                 # K-Means + Mini-Batch GD
│   ├── 4_kmeans_rmsprop.ipynb                       # K-Means + RMSProp
│   ├── 5_kmeans_adam.ipynb                          # K-Means + Adam
│   └── 6_comparison_kmeans_hierarchical_dbscan.ipynb
├── images/
├── presentation_script.md   # what to say in the presentation
├── requirements.txt
└── README.md
```

## Method
1. **Preprocessing:** standardization of the 10 numeric features
2. **K-Means from scratch:** every point belongs to the nearest centroid
   - **Loss** = average squared distance between every point and its centroid
   - **Gradient** for centroid j = `2/m · Σ (centroid − point)` over its points, so the optimizers move every centroid towards the mean of its points
3. **Optimizers:** Batch GD (all points per step), SGD (1 point), Mini-Batch GD, RMSProp and Adam (batches of 1024 points). Same starting centroids in all notebooks
4. **Silhouette score (written by hand):** for every point `s = (b − a) / max(a, b)`, where `a` = mean distance to its own cluster and `b` = mean distance to the nearest other cluster. Computed on a random sample of 5000 points (it compares every pair of points)
5. **Choosing k:** elbow method and silhouette for k = 2 … 8
6. **Comparison (notebook 6):** K-Means, Hierarchical (4 linkages × k = 2 … 6) and DBSCAN (Eps × MinPts) on the same sample of 5000 points, settings chosen with the silhouette. A result is valid only if every cluster has at least 5% of the points and DBSCAN marks at most 10% as noise

## Choosing k

| k | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| Loss | 7.96 | 6.99 | 6.42 | 5.85 | 5.32 | 5.11 | 4.92 |
| Silhouette | **0.217** | 0.174 | 0.150 | 0.159 | 0.170 | 0.155 | 0.148 |

The loss always goes down when k grows, so we use the **silhouette**: **k = 2** is the best.

![Choosing k](images/choose_k.png)

## Results: K-Means with the 5 optimizers (all 581,012 points)

| Optimizer | Updates | Time (s) | Final loss | Silhouette |
|---|---|---|---|---|
| Batch GD | 50 iterations (each on all points) | 4.77 | 7.9606 | 0.2168 |
| SGD | 581,012 (1 point each) | 8.31 | 7.9788 | 0.2168 |
| Mini-Batch GD | 2,840 (1024 points each) | **1.46** | 7.9621 | 0.2171 |
| RMSProp | 2,840 (1024 points each) | 1.48 | 7.9623 | 0.2170 |
| Adam | 2,840 (1024 points each) | 1.48 | 7.9620 | 0.2169 |

The starting loss is 12.49. The times include computing the loss on all points for the loss curves.

![Loss of the 5 optimizers](images/loss_comparison.png)

- **All 5 optimizers find the same 2 clusters** (same loss and silhouette).
- **Mini-Batch, RMSProp and Adam are the fastest:** they reach the final loss after only 100 updates (about 100,000 points, less than one pass over the data). Batch GD needs all 581,012 points for every single step.
- **SGD is the slowest** here: 581,012 tiny updates, one for every point, and its loss keeps jumping because every update uses one point.
- This is why **mini-batch K-Means** is used for big data.

## What the clusters mean

![K-Means clusters](images/kmeans_clusters.png)

| | Cluster A | Cluster B |
|---|---|---|
| Points | 220,997 | 360,015 |
| Aspect (direction of the slope) | ≈ 283° (**west**) | ≈ 78° (**east**) |
| Hillshade 9 am | 188 | **227** (morning sun) |
| Hillshade 3 pm | **180** (afternoon sun) | 120 |
| Elevation | 2971 m | 2952 m |

K-Means split the land by the **direction of the slope**: east-facing land gets the sun in the morning, west-facing land in the afternoon. Elevation, distances and the mix of forest types are almost the same in both clusters, so the clusters are **not** the forest types: K-Means finds the strongest structure in the features, not the labels we have in mind.

## Comparison: K-Means vs Hierarchical vs DBSCAN (sample of 5000 points)

| Algorithm | Best valid setting | Clusters | Silhouette |
|---|---|---|---|
| Hierarchical (AGNES) | complete linkage, k = 2 | 2 (4746 + 254 points) | **0.242** |
| K-Means | k = 2 | 2 (balanced) | 0.216 |
| DBSCAN | no valid setting | either many tiny clusters with a lot of noise, or 1 big cluster | – |

![Comparison](images/comparison.png)

- **Hierarchical** has the highest silhouette, but its small cluster (254 points, 5.1%) is only just above the 5% rule: it separates the land **far from water** (≈ 740 m vs 245 m). **K-Means** gives two big, balanced and easy to explain groups.
- **DBSCAN** gives no valid clustering: the data has **no dense groups separated by empty space**.
- **The silhouette can be fooled:** single and average linkage got silhouettes up to 0.54 by putting 1–3 outliers alone in a cluster. That is why we also check the cluster sizes.
- All silhouettes are low (≈ 0.2): the forest data changes gradually and has no clearly separated groups.
- On the full 581,012 points only **K-Means** can run: Hierarchical needs the distance between every pair of points.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```
