# Comparative Analysis of Machine Learning Approaches for Heatwave Event Prediction in India

## Overview

This repository accompanies the research paper:

**"Comparative Analysis of Machine Learning Approaches for Heatwave Event Prediction in India"**
[10.1038/s41598-025-04634-9](https://doi.org/10.1038/s41598-025-04634-9)

The primary objective of this work is to systematically analyze the impact of class imbalance on the performance of common machine learning models in the context of heatwave event prediction.

Heatwave events are rare compared to normal weather conditions, resulting in highly imbalanced datasets. Such imbalance can significantly bias learning algorithms and lead to misleading conclusions if model evaluation is not performed carefully. This project evaluates how different machine learning algorithms behave under severe class imbalance and identifies models that are more robust for rare-event prediction.

---

## Research Goal

The main goal of this project is:

> To quantify and compare the level of impact of class imbalance on the predictive performance of nine widely used machine learning models using a real-world, highly imbalanced heatwave dataset from India.

The study specifically aims to:

* Examine how class imbalance affects model learning and decision boundaries
* Compare model performance using imbalance-aware evaluation metrics
* Identify machine learning models that demonstrate resilience in rare-event classification scenarios

---

## Dataset Description

The weather data used in this study was obtained from **Visual Crossing Weather Data Services**:

* **Data source:** Visual Crossing Weather Data Services
* **Website:** [https://www.visualcrossing.com/weather/weather-data-services](https://www.visualcrossing.com/weather/weather-data-services)

This platform allows users to download historical and forecast weather data in CSV, JSON, or Excel formats, with flexible selection of features and geographic locations worldwide.

For this study, data was collected from a weather station in **India** (focused on Chennai) and includes over **20 meteorological features**, such as:

* Temperature-related variables (e.g., maximum, minimum, average temperature, and "feels like" values)
* Humidity
* Precipitation
* Solar radiation and related variables
* Additional atmospheric and environmental indicators

The target variable represents the occurrence of **heatwave events**, defined based on temperature thresholds and persistence criteria. Due to the rarity of heatwave events relative to normal conditions, the resulting dataset exhibits **severe class imbalance**, making it well-suited for studying imbalance effects in machine learning models.

> **Note:** The raw weather dataset is not included in this repository. Users can recreate the dataset by downloading data directly from the Visual Crossing platform and applying the preprocessing steps described in the notebooks.

---

## Machine Learning Models Evaluated

The following nine commonly used machine learning models are evaluated in this study:

* Random Forest
* Convolutional Neural Networks (CNN)
* Long Short-Term Memory Networks (LSTM)
* Support Vector Machines (SVM)
* Extreme Gradient Boosting (XGBoost)
* Light Gradient Boosting Machines (LightGBM)
* Transformer Networks
* Graph Neural Networks (GNN)
* Autoencoders

All models are trained and evaluated under identical experimental conditions to ensure a fair and meaningful comparison.

---

## Evaluation Metrics

Given the highly imbalanced nature of the dataset, model performance is assessed using evaluation metrics suitable for rare-event prediction, including:

* Precision
* Recall
* F1-score
* Receiver Operating Characteristic Area Under Curve (ROC-AUC)
* Precision–Recall Area Under Curve (PR-AUC)
* Confusion matrix–based analysis

Overall accuracy is not used as a primary evaluation metric due to its limited interpretability in imbalanced classification problems.

---

## Experimental Methodology

1. Collection of historical weather data from Visual Crossing for the selected Indian weather station
2. Feature selection and preprocessing of meteorological variables
3. Definition and labeling of heatwave events based on temperature thresholds and temporal persistence
4. Train–test split with preserved class distribution to maintain imbalance characteristics
5. Model training using default and tuned hyperparameters
6. Comparative evaluation using imbalance-aware metrics
7. Analysis of performance degradation attributable to class imbalance across different model families

All experiments were conducted using Jupyter Notebooks to ensure transparency, interpretability, and reproducibility of results.

---

## Repository Structure

```
.
├── notebooks/          # Experimentation and analysis notebooks
├── src/                # Reusable data processing and model implementation code
├── requirements.txt
├── README.md
└── .gitignore
```

The notebooks act as experiment drivers, while core processing and model logic are modularized within Python scripts for clarity and reuse.

---

## Experimental Results Summary

Below is a high-level summary of representative model performance on the test set, highlighting the effects of class imbalance on different learning paradigms:

* **Random Forest:** Strong overall performance with high ROC-AUC (≈ 0.996) and balanced precision–recall behavior for the minority class
* **Gradient Boosting (XGBoost, LightGBM):** High ROC-AUC (> 0.99) but reduced recall for rare heatwave events
* **Support Vector Machines:** High recall for minority class but poor precision, illustrating bias introduced by imbalance
* **Neural Networks (CNN, LSTM):** Performance degradation in minority class detection, with LSTM failing to detect heatwave events entirely
* **Graph Neural Networks and Autoencoders:** Limited effectiveness under extreme imbalance, emphasizing the importance of model suitability for tabular climate data

These results demonstrate that high accuracy and ROC-AUC scores may still mask poor minority-class performance, underscoring the necessity of imbalance-aware evaluation.

---

## Reproducibility

To reproduce the experiments presented in the paper:

1. Clone the repository

2. Install the required dependencies:

   ```
   pip install -r requirements.txt
   ```

3. Execute the notebook in the `notebook/` directory

All results reported in the paper are derived from these experiments.