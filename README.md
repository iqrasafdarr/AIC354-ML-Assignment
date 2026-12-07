# AIC354-ML-Assignment

**Course:** Machine Learning Fundamentals (AIC354), COMSATS University Islamabad, Sahiwal Campus
**Instructor:** Raheela Shahzadi
**Student:** Iqra Safdar (SP24-BCS-205)

Assignment 3 covers clustering (K-Means, DBSCAN, hierarchical) and Artificial Neural Networks with backpropagation. The full answers are in [`Assignment-03.pdf`](Assignment-03.pdf).

## Introduction

### Clustering
Clustering is an unsupervised learning technique that groups unlabelled data so that similar items end up together. It is used to discover hidden structure, such as customer segments or dense geographic areas.

- **K-Means** assigns points to K centroids and updates the centroids until they stabilise. K is chosen with the elbow method or silhouette score.
- **DBSCAN** groups points by density using ε and MinPts. It finds clusters of any shape and labels isolated points as noise.
- **Hierarchical clustering** builds a tree of nested clusters (a dendrogram) that can be cut at any level.

![Clustering](Images/Clustering.png)

### Artificial Neural Networks
An ANN is made of an input layer, hidden layers and an output layer of connected neurons. Each connection has a weight, each neuron has a bias, and activation functions add non-linearity. Forward propagation produces a prediction, a loss function measures the error, and backpropagation uses the chain rule to compute gradients that gradient descent uses to update the weights and biases.

![ANN and Backpropagation](Images/ANN-Backpropagation.png)

## Summary of Concepts Learned

| Topic | Key idea |
|---|---|
| K-Means | Centroid-based; needs K; sensitive to scale and outliers |
| DBSCAN | Density-based; core, border and noise points; no K needed |
| Hierarchical | Agglomerative (bottom-up) vs divisive (top-down); dendrogram; single vs complete linkage |
| Weights and bias | Weights set input influence; bias shifts the neuron's output |
| Loss function | Measures the gap between prediction and truth |
| Backpropagation | Chain rule moves the error backward to get a gradient for every parameter |
| Learning rate | Too high overshoots; too low trains slowly |

## Repository Structure

```
AIC354-ML-Assignment/
├── README.md
├── Assignment-03.pdf
└── Images/
    ├── Clustering.png
    └── ANN-Backpropagation.png
```
