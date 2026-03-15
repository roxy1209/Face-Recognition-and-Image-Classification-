# Numerical Methods for Face Recognition and Image Classification

This project implements a facial recognition and classification system using fundamental numerical linear algebra techniques. The focus is on dimensionality reduction and feature extraction to handle high-dimensional image data efficiently.

##  Overview

The system processes facial images and uses mathematical models to identify and classify them. It demonstrates how complex image data can be transformed into a lower-dimensional space while preserving essential features for accurate identification.

##  Methods & Algorithms

- **Power Method:** Used for finding the dominant eigenvalue and eigenvector, essential for PCA.
- **Principal Component Analysis (PCA):** Implements the **Eigenfaces** approach for dimensionality reduction.
- **Linear Discriminant Analysis (LDA):** Implements the **Fisherfaces** method to improve classification accuracy.
- **Cosine Similarity:** The metric used to compare new images against the trained database.

##  Workflow & Usage

The project follows a standard machine learning pipeline:

1. **Training Phase:** At the beginning of the process, you provide a set of **training images**. The system uses these to learn the "features" of each person and creates a mathematical representation (centroids) for each class.
2. **Classification Phase:** In the final section of the notebook, you can upload **new, unseen images**. The system projects these images into the previously learned space and classifies them by comparing them to the training data.


##  Tech Stack

- **Language:** Python
- **Libraries:** NumPy, Matplotlib, Scikit-Learn, OpenCV
- **Environment:** Google Colab

---
*Developed as part of the Numerical Methods course, January 2026.*
