# 🩺 Osteoporosis Risk Prediction

![Osteoporosis](https://www.1stchoicemedcare.com/wp-content/uploads/2025/05/heroimage0.284155001745241713.jpg.avif)



![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-0.24%2B-orange?style=flat-square&logo=scikit-learn)
![Pandas](https://img.shields.io/badge/pandas-1.3%2B-green?style=flat-square&logo=pandas)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

A comprehensive data science project analyzing patient health records to predict osteoporosis risk using machine learning.

## 📋 Project Overview
This project predicts osteoporosis risk by analyzing clinical, demographic, and lifestyle factors in patient data. Osteoporosis is a condition that weakens bones over time, making them fragile and more likely to break. It often develops slowly and may only be diagnosed after a minor fall or sudden impact causes a fracture. The condition is more common in older adults and is influenced by hormonal changes, nutrition, physical activity, weight, and medical history.

## 🎯 Key Objectives

- Analyze medical and lifestyle factors related to osteoporosis risk
- Identify key predictors of osteoporosis diagnosis
- Build accurate machine learning models for risk prediction
- Provide actionable insights for healthcare decision-making

## 📊 Dataset
The dataset includes patient records with demographics, medical history, lab values, and lifestyle information.

### Data Dictionary

| Column Name           | Description                                                  |
| --------------------- | ------------------------------------------------------------ |
| `ID`                  | Unique identifier for each patient                           |
| `Age`                 | Patient age                                                  |
| `Gender`              | Patient gender                                               |
| `Hormonal Changes`    | Whether the patient has experienced hormonal changes         |
| `Family History`      | Family history of osteoporosis                               |
| `Race/Ethnicity`      | Patient race or ethnicity                                    |
| `Body Weight`         | Patient body weight                                          |
| `Calcium`             | Calcium level                                                |
| `Vitamin D`           | Vitamin D level                                              |
| `Physical Activity`   | Patient physical activity level                              |
| `Smoking`             | Smoking status                                               |
| `Alcohol Consumption` | Alcohol consumption status                                   |
| `Medical Conditions`  | Relevant medical conditions                                  |
| `Medication`          | Medication or treatment history                              |
| `Prior Fracture`      | History of previous fractures                                |
| `Osteoporosis`        | Target label indicating osteoporosis diagnosis               |

## 🔍 Methodology

1. Data Preprocessing
   - Cleaned and prepared patient records
   - Normalized feature values and encoded categorical variables
   - Verified dataset completeness and data quality
2. Exploratory Data Analysis
   - Evaluated osteoporosis risk distribution across patients
   - Performed correlation analysis between features and the target
   - Visualized key trends and patterns
3. Machine Learning Modeling
   - Trained classification models to predict osteoporosis
   - Evaluated model performance and selected the best predictor
   - Interpreted feature importance for clinical relevance

## 📈 Key Findings

- **Age and Osteoporosis:** Older patients had a higher risk of osteoporosis compared to younger individuals, confirming age as a strong predictor.
- **Hormonal Changes:** Patients who experienced hormonal changes, such as postmenopausal status, showed elevated osteoporosis risk.
- **Nutrition and Bone Health:** Lower calcium and vitamin D levels were associated with increased osteoporosis risk, highlighting the importance of nutrition.
- **Physical Activity:** Active patients had lower osteoporosis risk compared to those with sedentary lifestyles.
- **Body Weight:** Patients with lower body weight showed a higher risk of osteoporosis.
- **Medical Conditions and Medication:** Conditions such as hyperthyroidism and medications like corticosteroids were linked to higher osteoporosis risk.

## 🛠️ Technologies Used

- Python 3.8+
- Pandas
- NumPy
- Scikit-learn
- Matplotlib & Seaborn

## 📁 Project Structure

```
Osteoporosis Risk Prediction/
├── Osteoporosis Risk Prediction.ipynb  # Main analysis notebook
├── osteoporosis.csv                    # Dataset
└── Osteoporosis Risk Prediction.pdf    # Project documentation
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Running the Analysis

1. Clone the repository
2. Navigate to the project directory
3. Open `Osteoporosis Risk Prediction.ipynb`
4. Run the notebook cells sequentially to reproduce the analysis

## 📊 Model Performance Metrics

| Model | Accuracy | Notes |
|-------|----------|-------|
| Logistic Regression | 0.97 | Strong predictive performance |
| Decision Tree | 0.935 | Good baseline model |

## 🎯 Impact & Applications
This project supports:

- Healthcare professionals in risk assessment
- Patients in understanding osteoporosis risk factors
- Researchers developing predictive clinical tools
- Data scientists benchmarking medical classification models

## 🔮 Future Enhancements

- Add advanced models like Random Forest, SVM, or neural networks
- Perform hyperparameter tuning for better accuracy
- Explore feature engineering and dimensionality reduction
- Deploy a prediction API for clinical use
- Expand to include additional patient cohorts and risk markers

## 📝 Conclusion
The analysis provides valuable insights into the factors influencing osteoporosis risk. By leveraging machine learning models, the project estimates osteoporosis probability from patient characteristics and medical history. Early identification of high-risk individuals enables targeted interventions and preventive care. Continued research can further improve risk assessment and guide more effective osteoporosis management strategies.

## 👤 Author

**Saif Eldeen** - Osteoporosis Risk Prediction Analysis

📧 Email: saifeldeenamr10@gmail.com

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Please submit pull requests or open issues.

---

⭐ If you find this project helpful, please give it a star!
