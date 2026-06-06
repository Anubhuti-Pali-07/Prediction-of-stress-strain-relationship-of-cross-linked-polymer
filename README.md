 Prediction of Stress-Strain Relationship of Cross-Linked Polymers

 Overview

This project develops machine learning models to predict the stress-strain behavior of cross-linked polymers using material composition and processing parameters. The work focuses on understanding the relationship between polymer formulation characteristics and mechanical performance while reducing the need for expensive and time-consuming experimental testing.

The project was conducted under the guidance of Dr. Deepak Kumar, NIT Jamshedpur.

Research Reproduction

This work successfully reproduces and validates the methodology presented in the research paper: Kishore et al.

"Machine Learning Computes the Elastic Response of Cross-Linked Polymers"

The reproduced machine learning models achieved performance closely matching the published results. The optimized XGBoost model achieved a cross-validation **R² score of 0.9916, compared to the reported R² score of 0.9939 in the original study.

The project further extends the original work by incorporating Explainable AI techniques to improve model interpretability and identify the key factors governing polymer elasticity.



 Objectives

- Predict stress-strain behavior of cross-linked polymers using machine learning.
- Compare the performance of multiple regression algorithms.
- Reproduce and validate results from published research.
- Interpret model predictions using Explainable AI techniques.
- Identify critical material and processing parameters affecting mechanical properties.


Dataset

The dataset consists of polymer formulation and processing parameters collected from published experimental studies.

Features

- Base Polymer (wt%)
- Cross Linker (wt%)
- Chain Molecular Weight of Base Polymer
- Chain Molecular Weight of Cross Linker
- Polymer Type
- Curing Temperature
- Repeat Unit Molecular Weight of Base Polymer
- Repeat Unit Molecular Weight of Cross Linker
- Crosslink Density
- Stress (MPa)

Target Variable

- Strain (%)


Machine Learning Models Evaluated

The following machine learning algorithms were trained and compared:

- Linear Regression
- K-Nearest Neighbors (KNN)
- Random Forest Regressor
- Support Vector Regression (SVR)
- XGBoost Regressor

Methodology

1. Data Cleaning and Preprocessing
2. Missing Value Treatment
3. Feature Encoding
4. Exploratory Data Analysis (EDA)
5. Train-Test Split
6. Hyperparameter Optimization
7. Cross-Validation
8. Model Evaluation
9. Explainable AI Analysis

 Results

Best Performing Model

XGBoost Regressor

Performance

| Metric | Value |
|----------|----------|
| Cross-Validation R² Score | 0.9916 |
| Published Research R² Score | 0.9939 |
| Reproduction Accuracy | ~95% Similar Performance |

The reproduced model successfully achieved performance closely matching the published research results.



 Explainable AI Analysis

To improve model transparency and interpretability, the following techniques were applied:

SHAP (SHapley Additive exPlanations)

Used to quantify the contribution of each feature toward model predictions.

Permutation Importance

Measured the impact of feature shuffling on model performance.

 Partial Dependence Analysis

Studied the influence of individual features on predicted strain behavior.



 Technologies Used

Programming Language

- Python

Libraries

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- SHAP
- SciPy

 Development Environment

- Google Colab
- Jupyter Notebook
- VS Code



 Repository Structure

```
Prediction-of-Stress-Strain-Relationship-of-Cross-Linked-Polymers
│
├── Polymer_Stress_Strain_Prediction.ipynb
├── carbon_data_no_nan.csv
├── requirements.txt
├── README.md
└── Screenshots
    ├── correlation_matrix.png
    ├── shap_summary.png
    ├── model_comparison.png
```



Key Learnings

- Research paper reproduction and validation
- Machine Learning model development
- Hyperparameter optimization
- Explainable AI techniques
- Scientific Machine Learning applications
- Data-driven materials engineering



Future Work

- Inverse design of polymer formulations from target mechanical properties.
- Application of deep learning architectures for polymer property prediction.
- Generalization testing on unseen polymer datasets.
- Integration of generative AI techniques for material discovery.



Author

Anubhuti Pali

B.Tech, Engineering and Computational Mechanics

National Institute of Technology Jamshedpur


 Acknowledgements

I would like to express my sincere gratitude to Dr. Deepak Kumar, NIT Jamshedpur, for his guidance and support throughout this research project.