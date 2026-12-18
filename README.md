# Hospital Stay Prediction

**DataMites Capstone Project | PRCP-1022**

A machine learning project focused on analysing hospital patient records and predicting hospital stay-duration categories using patient and hospital-related information.

## Project Overview

Hospital stay duration is an important factor in healthcare planning, resource allocation and hospital management.

The objective of this project is to analyse historical hospital patient data, identify patterns affecting the length of stay, and develop machine learning classification models to predict the expected stay-duration category.

**Domain:** Healthcare Analytics  
**Project Type:** Exploratory Data Analysis and Multiclass Classification

## Dataset

The project uses the Healthcare Analytics dataset provided as part of the DataMites capstone project.

- **Records:** 318,438
- **Features:** 18
- **Target Variable:** `Stay`
- **Target Type:** 11 hospital stay-duration categories

The dataset includes information such as:

- Hospital type, code, city and region
- Department and ward details
- Available extra rooms
- Bed grade
- Type of admission
- Severity of illness
- Patient age
- Visitors accompanying patients
- Admission deposit

The target variable represents stay-duration ranges rather than exact numbers of days.

## Project Workflow

1. Data loading and initial inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Univariate and bivariate analysis
5. Missing value treatment
6. Feature analysis and preparation
7. Patient-level train-test splitting
8. Feature encoding and scaling
9. Machine learning model development
10. Model evaluation and comparison
11. Feature importance analysis
12. Production model recommendation
13. Challenges and limitations report

## Machine Learning Models

The following models were developed and evaluated:

1. Dummy Classifier (Baseline)
2. Logistic Regression
3. Decision Tree Classifier
4. Random Forest Classifier
5. Extra Trees Classifier

## Model Performance Comparison

| Model | Accuracy | Macro F1-score | Weighted F1-score |
|---|---:|---:|---:|
| Random Forest | 28.27% | 22.35% | 28.85% |
| Logistic Regression | 25.99% | 20.68% | 27.84% |
| Decision Tree | 24.47% | 20.33% | 26.38% |
| Extra Trees | 22.58% | 16.65% | 23.36% |
| Dummy Classifier | 27.39% | 3.91% | 11.78% |

**Best-performing model:** Random Forest Classifier

Random Forest achieved the highest accuracy and F1-scores among the evaluated models.

## Feature Importance

The most influential features identified by the Random Forest model included:

| Feature | Importance |
|---|---:|
| Visitors_with_Patient | 32.11% |
| Admission_Deposit | 8.84% |
| Available_Extra_Rooms_in_Hospital | 3.88% |
| Ward_Type_S | 3.49% |
| Ward_Type_Q | 3.00% |

A separate experiment was conducted without `Visitors_with_Patient` to examine how model performance changes when visitor information is unavailable.

## Production Recommendation

The Random Forest model was selected based on its comparative performance.

However, the availability of `Visitors_with_Patient` must be considered:

- **Admission-time prediction:** The model without visitor information is more appropriate when visitor counts are unavailable at admission.
- **During-stay prediction:** The model with visitor information may be considered when this information is available at prediction time.

The model's predictive performance remains limited. Independent validation and further improvement are necessary before real-world deployment.

## Challenges and Limitations

Some of the challenges addressed during the project included:

- Missing values in selected features.
- Imbalanced distribution of stay-duration categories.
- Multiple records belonging to the same patients.
- Categorical variables with different numbers of unique values.
- Potential availability and timing concerns involving visitor information.
- Limited predictive performance across the different stay-duration categories.

A patient-level train-test split was used to prevent the same patient's records from appearing in both training and testing sets.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
Hospital_Stay_Prediction/
│
├── data/
│   └── raw/
│       └── HealthCareAnalytics.csv
│
├── notebooks/
│   └── HospitalStay_Prediction.ipynb
│
└── README.md
```

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/Hospital_Stay_Prediction.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Hospital_Stay_Prediction
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. Place the dataset in the `data/raw/` directory. The dataset is available through the original DataMites project resources.

5. Open the `notebooks/` directory and launch Jupyter Notebook:

   ```bash
   cd notebooks
   jupyter notebook
   ```

6. Open `HospitalStay_Prediction.ipynb` and execute the notebook cells.

## Author

**Danish Khan** Data Scientist

B.Tech – Computer Science and Engineering

GitHub: [danish2607](https://github.com/danish2607)

---
