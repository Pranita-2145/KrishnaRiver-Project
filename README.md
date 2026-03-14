# Machine Learning Based Water Quality Assessment of the Krishna River

A machine learning project that analyzes and predicts the water quality of the Krishna River using environmental parameters such as pH, Dissolved Oxygen (DO), conductivity, temperature, and biochemical oxygen demand (BOD).

This project uses **Random Forest** and **CatBoost** algorithms to classify water quality into categories such as **Good** and **Bad**, enabling more efficient environmental monitoring and decision-making.

---

## Project Overview

Water quality monitoring is essential for environmental sustainability, public health, agriculture, and industrial usage. Traditional water testing methods require extensive laboratory analysis and are time-consuming.

This project demonstrates how **Machine Learning can improve water quality assessment** by analyzing historical river data and predicting pollution levels more efficiently.

The study focuses on the **Krishna River**, one of India's major rivers flowing through:

- Maharashtra
- Karnataka
- Andhra Pradesh

---

## Objectives

- Analyze water quality parameters of the Krishna River
- Build machine learning models for water quality classification
- Compare performance of different algorithms
- Identify regions with higher pollution risk
- Provide a scalable framework for environmental monitoring

---

## Dataset

The dataset was obtained from **Government of India open data portal**:

Data Source:
https://data.gov.in

### Dataset Characteristics

- Original records: **180**
- Augmented dataset size: **~500 records**
- Data period: **2018 – 2022**
- Sampling frequency: **Seasonal monitoring**

### Water Quality Parameters Used

- Temperature
- pH
- Dissolved Oxygen (DO)
- Conductivity
- Biochemical Oxygen Demand (BOD)
- Nitrate (NO3-N)
- Fecal Coliform
- Total Coliform

These parameters are widely used indicators for determining water quality and pollution levels.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- CatBoost
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Machine Learning Models

Two machine learning algorithms were used:

### 1. Random Forest

Random Forest is an ensemble learning method that builds multiple decision trees and combines their predictions to improve accuracy and reduce overfitting.

**Performance:**
- Accuracy: **100%**
- Precision: **1.0**

---

### 2. CatBoost

CatBoost is a gradient boosting algorithm designed to efficiently handle categorical data and complex datasets.

**Performance:**
- Accuracy: **87.5%**
- Precision:
  - Good Water: **1.0**
  - Bad Water: **0.8**

---

## Results

The models were able to successfully classify water quality into **Good** and **Bad** categories.

### Key Observations

- **Maharashtra** shows the highest number of good water quality instances.
- **Andhra Pradesh** faces the highest pollution levels.
- **Random Forest outperformed CatBoost** in this study.

These results highlight the potential of machine learning for **real-time environmental monitoring systems**.

---

## Project Workflow

1. Data Collection
2. Data Preprocessing
3. Dataset Augmentation
4. Feature Selection
5. Model Training
6. Model Evaluation
7. Performance Comparison
8. Visualization and Analysis

---

## Visualizations

The project includes:

- Confusion matrices
- State-wise water quality distribution
- Bar charts for good vs bad water quality
- Model performance comparisons

---

## Challenges

Some challenges encountered during the project include:

- Limited dataset size
- Missing or inconsistent monitoring data
- Environmental variability across seasons and locations
- Model interpretability for regulatory use

---

## Future Improvements

Possible future extensions of this project include:

- Real-time water quality monitoring using **IoT sensors**
- Deployment as a **web dashboard**
- Integration with **mobile applications**
- Use of **Deep Learning models**
- Expansion to other rivers and water bodies
- Detection of emerging contaminants such as **microplastics and pharmaceuticals**

---

## Applications

- Environmental monitoring systems
- Government pollution control boards
- River conservation projects
- Smart water management systems
- Public health monitoring

---

## Repository Structure
