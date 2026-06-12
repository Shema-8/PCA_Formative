The Principal Component Analysis (PCA) is performed on the African Development Indicators.

Mathematics for Machine Learning – Formative Assessment 1 – Homework.Homework for Mathematics for Machine Learning – Formative Assessment 1.

### Project Overview

This is a Principal Component Analysis (PCA) implementation from scratch, with only NumPy and Matplotlib used. Its goal is to make an African Development Indicators dataset as compact as possible, but retain as much information (variance) as possible.

The implementation is based on the mathematical principles of PCA such as covariance matrix, eigenvalue decomposition, explained variance analysis, and projection onto principal components.

---

## Dataset Description

There are 15 African countries included in the dataset with development indicators.

### Features

* GDP Growth (%)
* Urbanization (%)
* Population Density
* Agricultural Employment (%)
* Internet Penetration (%)
CO₂ Emissions per Person
* Literacy Rate (%)
Foreign Direct Investment (% of GDP)

### Dataset Requirements Satisfied

Has over 7 features
Has missing values (NaN)
Only one of the columns contains data.One of the columns is not numeric (Country).
* Covers a wide range of key development issues in the continent

---

## Data Preprocessing

### Handling Non-Numeric Data

The value of the Country column is used as an identifier and is not used in numerical computations.

### Handling Missing Values

Missing values in:

* Literacy Rate
* FDI as % of GDP

The data were imputed by the median method.

### Standardization

All numeric features were standardized using:

z = (x − μ) / σ

This will ensure that each feature will equally participate in the PCA process.

---

## PCA Implementation Steps

The algorithm PCA has been implemented from scratch using NumPy:

1. Data preprocessing
2. Standardization
3. Covariance matrix computation
Calculate the eigenvalues and eigenvectors of a matrix.
6. Jacobian Eigensolver for solving a Diagonalizable matrix equation
6. Explained variance calculation
The selection of principal components is done dynamically.
9. Maximum Likelihood Estimation
Before and after PCA visualization.Visualization before and after PCA.

No machine learning libraries e.g. Scikit-learn were used.

---

## Explained Variance Analysis

Once the eigen decomposition, the amount of explained variance was determined for each principal component.

The cumulative explained variance was used to dynamically determine the optimal number of principal components.

### Selection Criterion

The threshold was 90% cumulative explained variance.

Results showed that:

4 main components accounted for about 90.13% of the total variance.

This left out the data from:

* 8 original features
* to 4 principal components

While removing the majority of information.

---

## Visualization

Two pictures were drawn:

### Before PCA

A scatter plot using original standardized features:

* GDP Growth (%)
* Urbanization (%)

### After PCA

A scatter plot using:

* Principal Component 1 (PC1)
* Principal Component 2 (PC2)

The PCA visualization is a method for reducing the dimensionality of the original features' information into a smaller number of dimensions, but retaining the overall structure of the data.

---

When using Dimensionality Reduction, information is lost.Dimensionality Reduction discards information.

The variance loss while reducing the 8 features to 4 principal components is ~ 9.87%

This discarded variance is primarily:

The ratio of literacy to illiteracy is only slightly higher than it is in the rest of the country.
* Country-specific FDI patterns
The variations in CO₂ emissions are minor.
* Unique demographic characteristics

The dominant economic and development trends are maintained.

---

## Performance Optimization

Benchmarking experiments were run on larger data sets to test scalability.

There were two approaches investigated:

1. Full PCA using eigen decomposition
Randomized PCA based on randomized SVD.

The performance over time was compared for different sizes of the data sets.

---

## Technologies Used

* Python
* NumPy
* Matplotlib
* Jupyter Notebook

---


## Authors

Group Members:

Shema Emmanuel


Study of mathematical foundations for machine learning.Mathematics for Machine Learning: Course.

Institution: African Leadership University

Year: 2025–2026
