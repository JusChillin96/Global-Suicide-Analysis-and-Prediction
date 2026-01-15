# 🌍 Global Suicide Rate Analysis & Prediction

### A Data Science project analyzing 30 years of global suicide trends and building a regression model to predict rates.

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![Library](https://img.shields.io/badge/Library-Scikit--Learn-orange?style=flat&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Completed-green)

## 📌 Project Overview
Suicide is a complex global issue. In this project, I analyzed a dataset covering **101 countries** over the span of **1985–2016** to identify key correlation factors.

I performed a deep Exploratory Data Analysis (EDA) to debunk common myths (like the relationship between wealth and happiness) and built a **Random Forest Regressor** to predict suicide rates based on demographic data.

## 📂 Dataset
The dataset is obtained from [Kaggle: Suicide Rates Overview 1985 to 2016](https://www.kaggle.com/russellyates88/suicide-rates-overview-1985-to-2016).

**Key Features:**
*   `Country`: 101 nations listed.
*   `Year`: Data range 1985–2016.
*   `Sex`: Male / Female split.
*   `Age`: 6 specific age groups.
*   `GDP Per Capita`: A proxy for national wealth.
*   `Suicides/100k`: The target variable (normalized suicide rate).

## 📊 Key Findings (EDA)
My analysis uncovered several critical insights:

1.  **The Gender Gap:** Across almost every country, male suicide rates are significantly higher (approx. 3-4x) than female rates.
2.  **Wealth ≠ Happiness:** The correlation between `GDP per Capita` and `Suicide Rate` is near zero. Richer countries do not necessarily have lower suicide rates.
3.  **Age Factors:** The highest suicide rates were consistently found in the "75+ years" demographic, while the lowest were in the "5-14 years" group.

<img width="996" height="547" alt="Age and Gender" src="https://github.com/user-attachments/assets/13b952e8-d705-4fd5-b2e6-6dab18391993" />
<img width="841" height="547" alt="Wealth and Suicide" src="https://github.com/user-attachments/assets/f931654d-05a4-4a67-9245-ef8e1fcc8216" />
<img width="842" height="470" alt="Suicide over the years" src="https://github.com/user-attachments/assets/50ccb68b-aa56-44cc-b06d-47f24f36bb2b" />
<img width="625" height="528" alt="Correlation Heatmap" src="https://github.com/user-attachments/assets/2ef9d54f-ad85-4497-bb0d-ff1656974adc" />

## ⚙️ Data Preprocessing
To prepare the data for the Regression Model:
1.  **Cleaning:** Dropped the `HDI for year` column (too many missing values) and removed the year `2016` (incomplete data).
2.  **Encoding:** Used **Label Encoding** to convert categorical variables (`Country`, `Sex`, `Generation`, `Age`) into machine-readable numerics.
3.  **Splitting:** Divided data into 80% Training and 20% Testing sets.

## 🤖 Model Building
I treated this as a **Regression Problem** (predicting a continuous value).

**Algorithm:** Random Forest Regressor (`n_estimators=100`)

**Performance Results:**
*   **R² Score:** 0.90 (The model explains 90% of the variance in the data).
*   **Feature Importance:** The model identified `Country` and `Sex` as the strongest predictors, far outweighing economic factors.

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/JusChillin96/Global-Suicide-Analysis-and-Prediction.git
