# Students-Stress-detection-using-GNN
Att-MSR-GraphSAGE: Attention-Guided Multi-Scale Residual Graph Neural Network for Human-Centric Stress Factor Modeling
**Overview**
This repository contains the complete implementation of Att-MSR-GraphSAGE, a novel attention-guided multi-scale residual graph neural network developed for human-centric stress factor analysis and classification.
The model integrates multi-scale residual propagation, channel-wise attention fusion, and graph-based relational reasoning to achieve superior interpretability and accuracy in modeling student stress factors from survey-derived data.


**Key Features**
Dataset: Student Stress-Level Dataset (1100 × 21) with 3 stress categories — Low (0), Moderate (1), and High (2).(https://www.kaggle.com/datasets/mdsultanulislamovi/student-stress-monitoring-datasets)

Graph Construction: Cosine similarity–based k-NN graph (k=8) using Scikit-learn, generating a topology-aware adjacency structure (1100×1100).

Models Implemented:

Baseline GraphSAGE — Mean aggregation for node-level relational learning.

MSR-GraphSAGE — Multi-Scale Residual extension for enhanced feature propagation.

Att-MSR-GraphSAGE (Proposed) — Channel-wise attention fusion applied over multi-scale embeddings to improve discriminative learning.

Performance: Achieved 95.0% accuracy and 95.4% F1-score on the student stress classification task, outperforming state-of-the-art GNN and deep learning baselines.

Frameworks: TensorFlow 2.19, Spektral 1.3.1, and Scikit-learn 1.5+.
