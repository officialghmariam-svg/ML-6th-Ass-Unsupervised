# Presentation Script - Unsupervised Learning (K-Means, Hierarchical, DBSCAN)

What to say, step by step. **Open** = what to show on the screen.

---

## 1. Introduction
**Open:** the README

"Hello. My assignment is about **unsupervised learning**, which means **clustering**.

In the previous assignments we had **labels**: we knew the right answer, like the price range of a phone, and the model learned to predict it. That is supervised learning.
In unsupervised learning there are **no labels**. The algorithm must find **groups of similar points** by itself.

I used **K-Means**, and I trained it with the **five optimizers**. The repository has **six notebooks**:
- notebooks 1 to 5 are K-Means with Gradient Descent, SGD, Mini-Batch, RMSProp and Adam,
- notebook 6 compares K-Means with the other two algorithms from the slides: **Hierarchical clustering** and **DBSCAN**.

To measure the quality of the clusters I used the **silhouette score**."

---

## 2. What the algorithm decides, and what we decide
"In clustering there is no target to predict. The algorithm decides two things:
1. for every point, **which cluster it belongs to**,
2. **the center of every cluster**, called the centroid.

We decide only a few things: the **number of clusters k**, the **features** we use, and the **optimizer** with its settings. After that, we look at the clusters and **explain** what they mean."

---

## 3. The data
**Open:** notebook 1, Step 2

"The dataset is **Covertype** from the UCI Machine Learning Repository. It is a **big dataset**: **581,012** patches of forest land in Colorado, every patch is 30 by 30 meters. There are no missing values.

I use the **10 numeric features**:
- elevation,
- aspect, which is the direction the slope faces,
- slope,
- the distances to water, roads and fire points,
- and the hillshade, which is the sunlight at 9 am, noon and 3 pm.

The file also has the real forest type, but I do **not** use it for training, because this is unsupervised. I only use it at the end, to understand the clusters."

---

## 4. Preparing the data
**Open:** Step 3

"I **scale** every feature to mean 0 and standard deviation 1. K-Means uses distances, so without scaling the elevation, which is about 3000 meters, would hide the slope, which is about 15 degrees.

The silhouette compares **every pair of points**. With 581,012 points that is about 170 billion distances, which is impossible. So I compute the silhouette on a **random sample of 5000 points**. This is the normal way to use it on big data."

---

## 5. How K-Means works
**Open:** Step 4

"Every cluster has a **centroid**, its center. Every point belongs to the **nearest** centroid.

The **loss** is the average squared distance between every point and its centroid. A small loss means the clusters are compact.

The **gradient** for every centroid is 2 over m, times the sum of (centroid minus point) for its points. When we move against the gradient, every centroid moves **towards the mean of its points**.

So K-Means has numbers that we can change step by step, the centroids, and a loss with a gradient. That is why we can train it with the optimizers.
Hierarchical clustering and DBSCAN do not have this: Hierarchical merges the closest clusters step by step, and DBSCAN counts neighbours inside a radius. They have no gradient, so the optimizers can not train them."

---

## 6. The silhouette score
**Open:** the silhouette function

"The silhouette score is from the slides. It measures how similar a point is to its own cluster, compared to the other clusters. For every point:
- **a** is the average distance to the points of its **own cluster**, this is the cohesion,
- **b** is the average distance to the points of the **nearest other cluster**, this is the separation,
- and **s = (b - a) / max(a, b)**.

It goes from -1 to +1. Close to +1 means the point is well inside its cluster, 0 means it is on the border between two clusters, and negative means it is probably in the wrong cluster.
The final score is the average over all the points. I wrote it by hand."

---

## 7. Choosing k
**Open:** Step 5 and the two plots

"First I need the **number of clusters, k**. I tried k from 2 to 8, and for every k I computed the loss and the silhouette.

| k | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| Loss | 7.96 | 6.99 | 6.42 | 5.85 | 5.32 | 5.11 | 4.92 |
| Silhouette | **0.217** | 0.174 | 0.150 | 0.159 | 0.170 | 0.155 | 0.148 |

The **loss always goes down** when k grows, because more centroids are always closer to the points. So the elbow method alone is not clear here.
The **silhouette was the highest for k = 2**, so I chose **k = 2**."

---

## 8. The optimizers
**Open:** Step 6 and Step 7

"I start with k random points as the centroids. I use the **same seed in all five notebooks**, so every optimizer starts from the same place and the comparison is fair. The starting loss is 12.49.

The five notebooks use five optimizers:
- **Batch Gradient Descent**, in notebook 1: every step uses **all 581,012 points**. With learning rate 1, this is the classic K-Means from the slides: every centroid moves to the mean of its points.
- **SGD**: every step uses **one point**, and only its nearest centroid moves a little towards it.
- **Mini-Batch**: every step uses **1024 points**. This is the idea of the well-known **Mini-Batch K-Means**, which is used for big data.
- **RMSProp**: every coordinate of every centroid gets its own step size.
- **Adam**: RMSProp plus momentum."

---

## 9. Results of the five optimizers
**Open:** Step 8 and the loss curve, then the README table

"These are the results on all 581,012 points:

| Optimizer | Time | Final loss | Silhouette |
|---|---|---|---|
| Batch GD | 4.8 s | 7.961 | 0.217 |
| SGD | 8.3 s | 7.979 | 0.217 |
| Mini-Batch | **1.5 s** | 7.962 | 0.217 |
| RMSProp | 1.5 s | 7.962 | 0.217 |
| Adam | 1.5 s | 7.962 | 0.217 |

All five optimizers found **the same two clusters**, with the same loss and the same silhouette.

The big difference is the **speed**. Mini-Batch, RMSProp and Adam were the fastest. They reached the final loss after only **100 updates**, which is about 100 thousand points, so before seeing the whole data even once. Batch Gradient Descent needs all 581 thousand points for **every single step**.
SGD was the slowest, because it makes 581 thousand tiny updates, one for every point, and its loss keeps jumping.

This difference did not appear in the previous assignments, because the data was small. With big data we can see why **mini-batch methods are used in practice**.

In the loss curves, Batch Gradient Descent is smooth, because every step uses all the data. The others are noisier, because every step uses only part of the data."

---

## 10. What the clusters mean
**Open:** Step 9, the centroid table, the scatter plot and the forest type table

"Now, what do the two clusters mean?

| | Cluster A | Cluster B |
|---|---|---|
| Points | 220,997 | 360,015 |
| Aspect | about 283 degrees, **west** | about 78 degrees, **east** |
| Sunlight at 9 am | 188 | **227** |
| Sunlight at 3 pm | **180** | 120 |
| Elevation | 2971 m | 2952 m |

The elevation and the distances are almost the **same** in both clusters. The big difference is the **aspect** and the **sunlight**: one cluster has slopes facing **east**, so they get the sun in the **morning**, and the other cluster has slopes facing **west**, so they get the sun in the **afternoon**.
So K-Means split the land by the **direction of the slope**. We never told it to do that; it found by itself that this is the clearest difference in the data.

When I compare the clusters with the real forest types, both clusters have almost the **same mix**. So the clusters are **not** the forest types. This is normal in unsupervised learning: K-Means finds the **strongest structure in the features**, not the labels we have in mind."

---

## 11. Notebook 6: the comparison
**Open:** notebook 6

"In notebook 6 I compare the three algorithms from the slides on the **same sample of 5000 points**, because Hierarchical clustering needs the distance between every pair of points and can not run on 581 thousand points.

I choose the settings of every algorithm with the silhouette:
- for **K-Means**, the number of clusters k,
- for **Hierarchical**, the linkage, which is how we measure the distance between two clusters: single, complete, average or ward, and the number of clusters,
- for **DBSCAN**, Eps, the radius of the neighbourhood, and MinPts, the minimum number of points in it.

But the silhouette **can be fooled**. Single and average linkage got silhouettes up to **0.54**, only because they put **1 to 3 outliers alone in a cluster**, and all the other points in one big cluster. That clustering is useless. So I added a rule: a result is valid only if every cluster has at least **5%** of the points, and DBSCAN marks at most **10%** of the points as noise.

The best valid results:

| Algorithm | Best setting | Silhouette |
|---|---|---|
| Hierarchical | complete linkage, k = 2 | **0.242** |
| K-Means | k = 2 | 0.216 |
| DBSCAN | no valid setting | - |

- **Hierarchical** had the highest silhouette, but its small cluster has only **254 points**, 5%. These are the places far from water. So it is almost an outlier group.
- **K-Means** had a slightly lower silhouette, but it gives **two big, balanced clusters** that are easy to explain.
- **DBSCAN** gave **no valid result**: with a small Eps it finds many tiny clusters and a lot of noise, and with a bigger Eps everything becomes one big cluster. DBSCAN needs **dense groups separated by empty space**, and this data does not have them; the points change gradually."

---

## 12. Conclusion
"To conclude:
- **K-Means** is the best choice for this big data: it gives clear, balanced clusters, and it is the only one of the three algorithms that can run on all 581 thousand points.
- **All five optimizers reach the same clusters**, and the **mini-batch optimizers are the fastest**, which shows why they are used for big data.
- **The silhouette must always be checked together with the cluster sizes**, because outliers can give a fake high score.
- All the silhouettes are low, about 0.2, because the forest data changes gradually and has no clearly separated groups. This is a fact about the data, not a mistake.

Thank you."

---

## Short answers to possible questions

| Question | Answer |
|---|---|
| Why do the optimizers work with K-Means? | It has centroids that we can move step by step, and a loss with a gradient |
| Why not with Hierarchical and DBSCAN? | They have no gradient: one merges clusters, the other counts neighbours |
| Why k = 2? | It had the highest silhouette; the loss always goes down with k, so it can not choose k alone |
| Why a sample for the silhouette? | It compares every pair of points; 581,012 points are too many |
| Why is Mini-Batch the fastest? | Every step uses only 1024 points, and it reached the minimum before seeing all the data |
| Why is the silhouette low? | The data changes gradually and has no clearly separated groups |
| Why did DBSCAN fail? | It needs dense regions separated by empty space; this data is connected |
| What is the 5% rule? | It stops us from choosing results where a few outliers are alone in a cluster |
