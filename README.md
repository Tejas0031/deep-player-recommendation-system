

# Deep Player Recommendation System

## Overview
This project builds a player recommendation system using Deep Learning and Unsupervised Machine Learning.  
An Autoencoder is used to learn compressed latent features from player statistics, and Cosine Similarity is applied on these encoded vectors to recommend similar players.  
KMeans clustering is used for player segmentation and pattern analysis.

## Techniques Used
- Autoencoders
- Cosine Similarity
- KMeans Clustering
- Silhouette Score
- Feature Scaling

## Tech Stack
Python, TensorFlow/Keras, Scikit-learn, Pandas, NumPy , matplotlib

## Workflow
1. Data preprocessing and normalization  
2. Train Autoencoder model  
3. Extract encoded features  
4. Compute Cosine Similarity for recommendations  
5. Apply KMeans clustering and evaluate with Silhouette Score  

## Output
- Top-N similar player recommendations  
- Player clusters  
- Training loss and visualization graphs  

