<h1 align="center"> HEALTHCARE PATIENT ANALYSIS SYSTEM (SYNTHETIC DATA)</h1>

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

## 🛠️ TECHNOLOGIES USED

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## 📊 DATASET DETAILS

The dataset contains **10,000 patient records** with the following attributes:

* Patient_ID
* Age (20–80)
* Gender (Male/Female)
* Blood Pressure (80–180)
* Sugar Level (70–200)
* Cholesterol (150–300)
* Heart Rate (60–120)

---

## ⚙️ FEATURES & WORKFLOW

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
* Pie chart (Percentage of risk levels)
* Histogram (Age distribution)
* Scatter plot (Age vs Blood Pressure)
* Box plot (Cholesterol spread)
* Heatmap (Correlation matrix)

---

## 📈 KEY INSIGHTS

* Percentage of high-risk patients
* Most common risk category
* Average health metrics per risk group
* Correlation between vital parameters

---

## 🚀 HOW TO RUN

1. Install required libraries:

```
pip install pandas numpy matplotlib seaborn
```

2. Run the script:

```
python healthcare_analysis.py
```

---

## 📌 OUTPUT

* Console-based statistical results
* Graphical visualizations
* Risk classification of patients

---

## 🔮 FUTURE IMPROVEMENTS

* Add Machine Learning models for prediction
* Use real-world datasets (if available)
* Build a web dashboard for visualization
* Integrate database storage

---

## 📄 LICENSE

This project is for **educational purposes only**.

---

## 👨‍💻 AUTHOR

Developed as part of a data analysis learning project.
