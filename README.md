<div align="center">

# 🛒 Customer Segmentation: K-means vs Hierarchical vs DBSCAN

**Segmenting the 440 clients of a wholesale distributor by annual spend, and comparing three clustering families on the same data.**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)](https://scipy.org/)
[![Dataset](https://img.shields.io/badge/Dataset-UCI%20Wholesale%20Customers-blue)](https://archive.ics.uci.edu/dataset/292/wholesale+customers)

<img src="assets/kmeans_cluster_profiles.png" width="60%" alt="Radar chart of K-means cluster spending profiles"/>

</div>

---

## ✨ Highlights

- 📊 **Full EDA**: skewed spend distributions, correlations (Grocery ↔ Detergents_Paper ↔ Milk)
- 🔢 **Choosing K**: elbow method combined with the silhouette score
- 🧩 **Three algorithms compared**: K-means, agglomerative (Ward), DBSCAN (ε / min_samples exploration, outlier detection)
- 🧭 **PCA projection** to visualise and compare the three partitions
- 🧪 **Statistical testing** (ANOVA and Kruskal-Wallis) of the differences between cluster profiles
- 🏷️ **External validation**: clusters cross-tabulated with the true `Channel` (Horeca / Retail) and `Region`

## 🔍 Selected results

<table>
<tr>
<td><img src="assets/elbow_silhouette.png" alt="Elbow method and silhouette score"/></td>
<td><img src="assets/kmeans_vs_channel.png" alt="K-means clusters versus Channel"/></td>
</tr>
<tr>
<td align="center"><sub>Choosing K: elbow and silhouette</sub></td>
<td align="center"><sub>Clusters recover the Horeca / Retail split without ever seeing it</sub></td>
</tr>
</table>

<p align="center"><img src="assets/pca_kmeans_hierarchical_dbscan.png" width="90%" alt="PCA view of K-means, hierarchical and DBSCAN partitions"/><br/><sub>The three partitions on the first two principal components (DBSCAN noise in red)</sub></p>

## 🗺️ Notebook outline

| Part | Content |
|---|---|
| Data | Loading, description, EDA, standardisation |
| A | K-means: principle, choice of K, fit, evaluation, interpretation |
| B | Hierarchical clustering (Ward linkage): fit, evaluation, comparison with K-means |
| C | DBSCAN: parameter exploration, fit, evaluation |
| D | Global comparison: summary table, PCA view, cluster profiles and tests, Channel / Region |
| E | Conclusion and business reading of the segments |

## 🚀 Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
jupyter notebook segmentation_clients_clustering.ipynb
```

The dataset is public: [UCI Machine Learning Repository, Wholesale customers](https://archive.ics.uci.edu/dataset/292/wholesale+customers). Save it as `Wholesale_customers_data.csv` next to the notebook.

## 👤 Author

**Abderrahmane Larhouil**, École Mohammadia d'Ingénieurs, Modelling & Scientific Computing (2025).

> The notebook is written in French.
