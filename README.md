# **Physiological Indicators for Chronic Disease Prediction**

## **📌 Project Overview**

In the modern healthcare landscape, early detection of chronic diseases is critical for improving patient outcomes. This project analyzes a dataset of patient health records to identify specific physiological markers that act as reliable predictors for major medical conditions.

The primary goal is to answer the business question:

**"How do key physiological metrics—specifically Blood Glucose, BMI, and Cholesterol—correlate with the diagnosis of major medical conditions such as Diabetes, Hypertension, and Obesity?"**

## **📂 Dataset**

The analysis utilizes the **Healthcare Risk Factors Dataset** (Sourced from Kaggle).

* **Source:** [Healthcare Risk Factors Dataset](https://www.kaggle.com/datasets/abdallaahmed77/healthcare-risk-factors-dataset)
* **Volume:** \~30,000 raw patient records.  
* **Key Features:**  
  * Medical Condition: The target variable (Diabetes, Hypertension, Obesity, etc.).  
  * Glucose: Blood glucose level (mg/dL).  
  * BMI: Body Mass Index.  
  * Cholesterol: Cholesterol level (mg/dL).  
  * Age, Gender, Blood Pressure.

*Note: The raw data required significant cleaning, including removing noise columns and handling missing values.*

## **⚙️ Methodology**

The analysis was performed using **Python (Pandas, Matplotlib, Seaborn)** following this workflow:

1. **Data Cleaning:**  
   * Removed unstructured noise columns (random\_notes, noise\_col).  
   * Dropped rows with missing Medical Condition or Age values.  
   * Converted data types for accurate analysis.  
2. **Exploratory Data Analysis (EDA):**  
   * Assessed the distribution of medical conditions (identified significant class imbalance favoring Hypertension and Diabetes).  
3. **Statistical Analysis:**  
   * Calculated average metrics per condition.  
   * Generated a Correlation Matrix to identify inter-variable relationships.  
4. **Visualization:**  
   * Created targeted box plots to isolate the specific impact of Glucose, BMI, and Cholesterol on disease diagnosis.

## **📊 Key Findings**

### **1\. Diabetes & Glucose**

* **Finding:** Glucose levels are the single strongest predictor for Diabetes.  
* **Stat:** Diabetic patients have a median glucose level of **\~180 mg/dL**, nearly double that of healthy patients (\~94 mg/dL).

### **2\. Obesity & BMI**

* **Finding:** BMI is the defining metric for Obesity, but it also carries secondary risks.  
* **Stat:** The Obesity group has an average BMI of **35.19**, significantly higher than the baseline.

### **3\. Hypertension & Cholesterol**

* **Finding:** Hypertension is the most complex condition but shows the strongest link to elevated cholesterol.  
* **Stat:** Hypertension patients consistently presented the highest average Cholesterol levels (**230.35 mg/dL**).

### **4\. Correlations**

* **Glucose vs. HbA1c (0.63):** Strong positive correlation, suggesting HbA1c tracks closely with spot glucose tests.  
* **Age vs. Blood Pressure (0.33):** Moderate correlation indicating blood pressure naturally rises with age in this population.

## **🚀 How to Run the Analysis**

### **Prerequisites**

* Python 3.x  
* Libraries: pandas, matplotlib, seaborn

### **Steps**

1. Clone this repository.  
2. Ensure the dataset file dirty\_v3\_path.csv is in the root directory.  
3. Run the analysis script:  
   python analysis\_script.py

4. The script will generate the following visualization images:  
   * figure1\_distribution.png  
   * figure2\_targeted\_metrics.png  
   * figure3\_correlation.png

## **📜 Conclusion & Recommendations**

Based on the data, healthcare providers should prioritize **BMI reduction programs**, as BMI correlates with both Obesity and hidden Cholesterol risks. Additionally, **Diabetes screening** can be streamlined by using Glucose tests as a primary filter before utilizing more expensive HbA1c diagnostics.