# optimization-operations-research
Mathematical modeling and resolution of optimization problems using Python
# Unsupervised Learning & Clustering Analysis

## Project Overview
This project applies unsupervised machine learning techniques to analyze a high-dimensional dataset of Pokémon sprites and attributes. The goal was to discover latent structures and groupings within the data without predefined labels.

## Technical Methodology
* **Dimensionality Reduction:** Utilized Principal Component Analysis (PCA) to visualize high-dimensional sprite data in 2D space.
* **Clustering Algorithm:** Implemented **K-Means** (k=8) to segment data points based on feature similarity.
* **Model Validation:** Applied the **Silhouette Coefficient** to verify local maxima and ensure cluster coherence.

## Key Analysis
* **Feature Engineering:** Calculated "size" metrics based on non-empty pixel density in sprite matrices.
* **Correlation Study:** Analyzed the relationship between cluster centroids and stats (HP, Attack, Speed) to test hypotheses regarding size vs. strength.
* **Visualization:** Generated centroid markers and color-coded cluster maps to interpret the model's spatial distribution.

## Relevance to AI Research
Understanding latent spaces and clustering is fundamental for working with Embeddings and Generative Models. This project demonstrates the ability to evaluate model performance in unsupervised settings, a core challenge in modern AI.
