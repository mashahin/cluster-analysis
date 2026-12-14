# Cluster Analysis (`cluster-analysis`)

Unsupervised machine learning and customer/spatial segmentation workflows applying K-Means, hierarchical clustering, and DBSCAN in Python.

---

## Overview

This repository demonstrates practical unsupervised learning techniques for discovering latent groupings, spatial densities, and hierarchical structures in unlabeled datasets. It includes both interactive Jupyter notebooks and standalone Python scripts illustrating density-based clustering (`DBSCAN`) and agglomerative hierarchical clustering (`Ward` linkage) across structured and unstructured spatial distributions.

## Repository Structure

```text
cluster-analysis/
├── dbscan.ipynb                          # Interactive notebook exploring DBSCAN density-based clustering
├── dbscan.py                             # Standalone Python script implementing DBSCAN clustering
├── ward-structured-vs-unstructured.py    # Comparison of Ward hierarchical clustering on structured vs. unstructured data
├── .gitignore                            # Git ignore rules for Python and Jupyter artifacts
└── README.md                             # Project documentation
```

## Key Workflows & Algorithms

### 1. Density-Based Spatial Clustering (`dbscan.ipynb` & `dbscan.py`)
* **Core Concepts:** Identifies high-density regions separated by low-density noise without requiring a pre-specified number of clusters ($k$).
* **Parameter Tuning:** Configures neighborhood radius (`eps`) and minimum cluster density (`min_samples`) to isolate arbitrary-shaped clusters and flag outliers/noise points (`label = -1`).
* **Visualization:** Plots cluster assignments and noise boundaries for intuitive spatial inspection.

### 2. Hierarchical Clustering (`ward-structured-vs-unstructured.py`)
* **Agglomerative Ward Linkage:** Minimizes within-cluster variance when merging adjacent clusters bottom-up.
* **Connectivity Constraints:** Contrasts unconstrained (unstructured) clustering against spatial/graph-constrained (structured) clustering to show how topological constraints preserve contiguous neighborhoods.

## Prerequisites & Setup

1. **Python 3.8+** installed on your system.
2. Install the required scientific Python libraries:
   ```bash
   pip install numpy pandas scikit-learn matplotlib scipy jupyter
   ```

## Usage

### Run Standalone Python Scripts
```bash
# Execute DBSCAN clustering workflow
python dbscan.py

# Compare structured vs. unstructured Ward hierarchical clustering
python ward-structured-vs-unstructured.py
```

### Explore the Interactive Notebook
```bash
jupyter notebook dbscan.ipynb
```

## License
