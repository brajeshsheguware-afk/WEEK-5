<h1 align="center"> HEALTHCARE PATIENT ANALYSIS SYSTEM </h1>

<h2>OVERVIEW</h2>

This project is a **Healthcare Patient Analysis System** that generates synthetic patient data and performs **data cleaning, validation, statistical analysis, and visualization** to identify health risk patterns.

Due to privacy concerns in real-world healthcare data, this system uses **randomly generated data** to simulate patient records and demonstrate analysis techniques.

---

<h2>OBJECTIVES</h2>

* Generate synthetic patient healthcare data
* Clean and validate the dataset
* Perform statistical analysis
* Classify patients based on health risk
* Visualize patterns and relationships in data

---

<h2>TECHNOLOGIES USED</h2>

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

<h2>DATASET DETAILS</h2>

The dataset contains **10,000 patient records** with the following attributes:

* Patient_ID
* Age (20–80)
* Gender (Male/Female)
* Blood Pressure (80–180)
* Sugar Level (70–200)
* Cholesterol (150–300)
* Heart Rate (60–120)

---

<h2>FEATURES & WORKFLOW</h2>

### 1. DATA GENERATION

* Synthetic data generated using NumPy
* Ensures reproducibility with random seed

### 2. DATA CLEANING

* Handles missing values
* Removes duplicates
* Standardizes gender values
* Validates acceptable ranges

### 3. STATISTICAL ANALYSIS

* Mean, Median, Mode
* Standard Deviation
* Descriptive statistics

### 4. RISK CLASSIFICATION

Patients are categorized into:

* **HIGH RISK** → High BP, Sugar, or Cholesterol
* **MEDIUM RISK** → Moderate levels
* **LOW RISK** → Normal levels

### 5. DATA GROUPING

* Age-wise risk distribution
* Gender-wise risk distribution

### 6. CORRELATION ANALYSIS

* Relationship between health parameters
* Correlation matrix and heatmap

### 7. DATA VISUALIZATION

* Bar chart (Risk distribution)
<img width="558" height="495" alt="image" src="https://github.com/user-attachments/assets/29f29930-981f-451e-945b-eba1d6b5d6c8" />


* Pie chart (Percentage of risk levels)
<img width="412" height="390" alt="image" src="https://github.com/user-attachments/assets/61070b82-052a-470d-b09a-a7134a728745" />



* Histogram (Age distribution)
<img width="566" height="437" alt="image" src="https://github.com/user-attachments/assets/1c5e116c-5e53-4305-9397-8baaf7783fc4" />



* Scatter plot (Age vs Blood Pressure)
<img width="570" height="431" alt="image" src="https://github.com/user-attachments/assets/dbaf0274-99f8-4001-9fb5-88e8e2a3e4ae" />



* Box plot (Cholesterol spread)
<img width="520" height="434" alt="image" src="https://github.com/user-attachments/assets/93a58c11-21b4-4a89-8304-62ac0fe54296" />



* Heatmap (Correlation matrix)


  <img width="604" height="509" alt="image" src="https://github.com/user-attachments/assets/e9e18a37-d9ba-4a7a-8304-d65b2d761fd8" />




---

<h2>KEY INSIGHTS</h2>

* Percentage of high-risk patients
* Most common risk category
* Average health metrics per risk group
* Correlation between vital parameters



---

##  OUTPUT

* Console-based statistical results
* Graphical visualizations
* Risk classification of patients

---

## FUTURE IMPROVEMENTS

* Add Machine Learning models for prediction
* Use real-world datasets (if available)
* Build a web dashboard for visualization
* Integrate database storage

---

