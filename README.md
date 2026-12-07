# AIC354-ML-Assignment

Assignment 3 for **Machine Learning Fundamentals (AIC354)**, COMSATS University Islamabad, Sahiwal Campus.
Topics: Clustering (K-Means, DBSCAN, Hierarchical) and Artificial Neural Networks with Backpropagation.

**Author:** Aleena Amjad (SP24-BCS-089)
**Full assignment:** [Assignment-03.pdf](Assignment-03.pdf)

## Introduction

### Clustering
Clustering is an unsupervised learning technique. It groups similar data points together when no labels are available, so we can discover natural patterns in data.

- **K-Means:** you choose K, and the algorithm repeatedly assigns points to the nearest centroid and moves the centroids until they settle. Best for round, similar-sized groups. K can be chosen with the Elbow method or Silhouette score.
- **DBSCAN:** groups points in dense regions using two settings, epsilon (radius) and MinPts (minimum neighbours). It finds clusters of any shape and labels isolated points as noise (core, border and noise points).
- **Hierarchical:** builds a tree (dendrogram) by merging clusters (agglomerative) or splitting them (divisive). Single linkage uses the closest pair of points, complete linkage uses the farthest pair.

![Clustering](Images/Clustering.png)

### Artificial Neural Networks (ANN)
An ANN has an input layer, hidden layers and an output layer. Each connection has a **weight**, each neuron has a **bias**, and an **activation function** adds non-linearity.

- **Forward propagation:** inputs flow through the layers to give a prediction.
- **Loss function:** measures how wrong the prediction is.
- **Backpropagation:** sends the error backward with the chain rule to get the gradient of every weight and bias.
- **Gradient descent:** updates parameters with `w = w - learning_rate * dL/dw`. A learning rate that is too high makes training unstable, too low makes it slow.

![ANN and Backpropagation](Images/ANN-Backpropagation.png)

## Summary of Concepts Learned

| Topic | Key idea |
|---|---|
| Clustering | Finding groups in unlabelled data |
| K-Means | Centroid based, needs K, sensitive to outliers |
| DBSCAN | Density based, handles noise and odd shapes |
| Hierarchical | Dendrogram, cut the tree to pick groups |
| ANN | Layers of neurons with weights, bias and activations |
| Backpropagation | Error goes backward, gradients update the weights |

## Repository Structure

```
AIC354-ML-Assignment/
├── README.md
├── Assignment-03.pdf
└── Images/
    ├── Clustering.png
    └── ANN-Backpropagation.png
```
