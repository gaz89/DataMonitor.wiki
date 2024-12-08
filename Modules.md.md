# Modules Overview

The **DataMonitor** pipeline consists of three key modules designed to detect Out-of-Distribution (OOD) inputs and monitor data drift over time. Each module serves a specific purpose and incorporates advanced methodologies to address real-world challenges in medical imaging datasets.

---

## Feature Extraction Module

The **Feature Extraction Module** transforms raw image data into structured feature representations that can be analyzed quantitatively. This module supports both **supervised** and **unsupervised** learning methods, accommodating datasets with or without labels. Additionally, it includes radiomics feature extraction for clinically relevant features.


### **Key Features**

1. **Supervised Learning**:
   - **Pretrained Models**:
     - **Method1**: Use general-purpose CNNs (e.g., VGG16, ResNet) as feature extractors. These pretrained networks project high-dimensional image data into a reduced, meaningful feature space. Features extracted from reference datasets are used to monitor shifts without the need for a task-specific model.
     - **Method 2**: Use task-specific models trained for a specific objective (e.g., pneumonia detection in chest X-rays). These models leverage learned representations that align closely with the specific task, enabling better detection of shifts related to the task.

   - **Contrastive Learning**:
     - A supervised contrastive learning approach is used to distinguish in-distribution (reference) data from out-of-distribution (test) samples.
     - The model is trained to:
       - Maximize similarity among samples from the same distribution.
       - Minimize similarity with out-of-distribution samples.
     - This method creates a specialized feature space optimized for robust OOD detection.

2. **Unsupervised Learning**:
   - Uses techniques such as:
     - Autoencoders to learn compressed representations of the data and identify deviations in reconstruction errors.
     - Dimensionality reduction (e.g., PCA, t-SNE, UMAP) to visualize and identify clusters or anomalies.



3. **Radiomics Features**:
   - Extracts domain-specific features from medical images, such as:
     - **Texture**: Gray-Level Co-occurrence Matrix (GLCM), Gray-Level Run Length Matrix (GLRLM).
     - **Shape**: Compactness, Sphericity, Ellipticity.
     - **Intensity**: Histogram-based features (mean, standard deviation, skewness).
     - **Spatial Patterns**: Edge density, spatial heterogeneity.

---

## **OOD Metric Generation Module**

The **OOD Metric Generation Module** quantifies deviations between reference (in-distribution) and test (potentially out-of-distribution) data. This module employs **similarity-based metrics** and **distance-based metrics** to measure shifts in data distributions. These metrics can be computed over raw data, feature embeddings, or outputs from a trained model. Examples of the metrics in **DataMonitor** include:

#### 1. **Cosine Similarity**
- **Description**: Measures the cosine of the angle between two feature vectors, indicating their directional alignment.
- **Formula**:
  \[
  \text{Cosine Similarity} = \frac{\vec{A} \cdot \vec{B}}{||\vec{A}|| \cdot ||\vec{B}||},
  \]
  where \( \vec{A} \) and \( \vec{B} \) are the two feature vectors, and \( ||\vec{A}|| \) is the Euclidean norm of \( \vec{A} \).
- **Range**: [-1, 1]
  - \( 1 \): Identical vectors.
  - \( 0 \): Orthogonal vectors.
  - \( -1 \): Opposite vectors.


#### 2. **Correlation Coefficient**
- **Description**: Computes the linear correlation between two datasets. A high positive correlation indicates similar distributions.
- **Formula**:
  \[
  r = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n}(x_i - \bar{x})^2 \cdot \sum_{i=1}^{n}(y_i - \bar{y})^2}},
  \]
  where \( x \) and \( y \) are the two datasets, and \( \bar{x} \), \( \bar{y} \) are their means.
- **Range**: [-1, 1]
  - \( 1 \): Perfect positive correlation.
  - \( 0 \): No correlation.
  - \( -1 \): Perfect negative correlation.


#### 3. **Maximum Mean Discrepancy (MMD)**
- **Description**: Measures the difference between the mean embeddings of two distributions \( p \) and \( q \) in a reproducing kernel Hilbert space (RKHS).
- **Formula**:
  \[
  MMD^2 = \frac{1}{m^2-m} \sum_{i=1}^{m} \sum_{j \neq i}^{m} \kappa(z_i, z_j) + \frac{1}{n^2-n} \sum_{i=1}^{n} \sum_{j \neq i}^{n} \kappa(z'_i, z'_j) - \frac{2}{mn} \sum_{i=1}^{m} \sum_{j=1}^{n} \kappa(z_i, z'_j),
  \]
  where \( \{z_i\}_{i=1}^m \sim p \), \( \{z'_i\}_{i=1}^n \sim q \), and \( \kappa \) is a kernel function.
- **Kernel Example (RBF)**:
  \[
  \kappa(z, \tilde{z}) = \exp\left(-\frac{||z-\tilde{z}||^2}{\sigma}\right),
  \]
  where \( \sigma \) is the median pairwise distance.
- **Range**: [0, ∞]
  - Lower values indicate more similarity.


#### 4. **Mahalanobis Distance**
- **Description**: Quantifies the distance between a point and a distribution, accounting for covariance.
- **Formula**:
  \[
  d^2 = (x-\mu)^T \Sigma^{-1} (x-\mu),
  \]
  where \( \mu \) is the mean vector, and \( \Sigma \) is the covariance matrix.
- **Range**: [0, ∞]
  - Lower values indicate closer proximity to the reference distribution.


#### 5. **Earth Mover's Distance (EMD)**
- **Description**: Quantifies the minimum cost of transforming one distribution into another, interpreted as the "work" required to align two distributions.
- **Range**: [0, ∞]
  - Lower values indicate greater similarity.


### **Post-hoc and Model-Agnostic Analysis**

The **OOD Metric Generation Module** provides flexibility by enabling post-hoc, model-agnostic analysis. This means the metrics can be applied independently of the specific model or task. These 

- These metrics can quantify deviations between reference and test distributions without requiring task-specific models.
- They can help pinpoint out-of-distribution images in datasets or inputs during deployment.
- They can detect and flag anomalies in live data streams for manual review.
- Facilitate comparison between datasets, such as identifying differences in cross-modality (e.g., CT vs. X-ray) or cross-institutional data (e.g., datasets collected at different medical centers).



---

## 3. Statistical Process Control (SPC) Module

The **SPC Module** monitors dataset stability over time and flags deviations using **Statistical Process Control (SPC)** techniques. This module is critical for detecting data drift during model deployment.

### **Key Methods**
- **Sigma Rules**: Detects outliers by identifying data points beyond a certain number of standard deviations from the mean.
- **Cumulative Sum (CUSUM)**:
  - Tracks small, incremental changes over time.
  - Useful for early drift detection.
- **Bernoulli CUSUM**:
  - Monitors binary outcomes (e.g., OOD detected or not).
  - Designed for real-time applications with live data streams.

### **Control Limits**
Control limits define thresholds for detecting significant deviations. These thresholds can be customized based on:
- Expected variability in the data.
- Desired sensitivity and specificity.

### **Applications**
- **Temporal Drift Detection**: Identifies shifts in data distributions over time.
- **Quality Monitoring**: Ensures datasets remain within the acceptable range during model inference.
- **Scenario-Based Drift Monitoring**:
  - Sudden shifts (e.g., change in imaging protocol).
  - Gradual drifts (e.g., demographic changes in the patient population).

---

### Intended Use
DataMonitor is intended for:
- Developers seeking to identify and address OOD inputs or dataset drifts in AI/ML pipelines.
- Researchers monitoring live data streams for model stability and performance.

---

This comprehensive modular design enables **DataMonitor** to address a wide range of challenges in medical imaging datasets, ensuring robust performance in real-world deployments.

For further details on how to use each module, explore the [Examples](./Data-Examples) section.
