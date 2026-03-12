# Titanic Data Analysis

## Overview
This project performs **Exploratory Data Analysis (EDA)** on the Titanic passenger dataset using Python.  
The objective of the project is to analyze passenger data and identify patterns that influenced survival during the Titanic disaster.

The analysis focuses on factors such as **gender, age, passenger class, and fare**, and how they affected survival probability.

---

## Technologies Used
- Python  
- Pandas  
- Matplotlib  
- Seaborn  

---

## Dataset
The dataset used in this project is the **Titanic dataset**, which contains information about passengers aboard the Titanic.

Key attributes in the dataset include:

- PassengerId – Unique passenger identifier  
- Survived – Survival status (0 = No, 1 = Yes)  
- Pclass – Passenger class (1st, 2nd, 3rd)  
- Name – Passenger name  
- Sex – Gender of passenger  
- Age – Passenger age  
- SibSp – Number of siblings/spouses aboard  
- Parch – Number of parents/children aboard  
- Fare – Ticket fare  
- Embarked – Port of embarkation  

---

## Project Workflow

### 1. Data Loading
The dataset is loaded using the **Pandas** library for further analysis.

### 2. Data Exploration
Basic dataset information is explored using:
- `head()` for previewing rows
- `info()` for structure and data types
- `describe()` for statistical summary

### 3. Data Cleaning
To prepare the dataset for analysis:
- Missing values in the **Age** column were filled using the median age.
- Missing values in the **Embarked** column were filled using the most frequent value.
- The **Cabin** column was removed because it contains a large number of missing values.

### 4. Data Visualization
Visualizations were created to better understand relationships in the data.

Graphs generated include:
- Survival Count
- Survival by Gender
- Age Distribution
- Passenger Class vs Survival
- Correlation Heatmap

These visualizations help identify patterns in survival rates among different passenger groups.

---

## Visualizations

### Survival Count
![Survival Count](survival_count.png)

### Survival by Gender
![Survival by Gender](gender_survival.png)

### Age Distribution
![Age Distribution](age_distribution.png)

### Passenger Class vs Survival
![Passenger Class vs Survival](class_survival.png)

### Correlation Heatmap
![Correlation Heatmap](correlation_heatmap.png)

---

## Project Structure

titanic-data-analysis  
│  
├── titanic_analysis.py  
├── titanic.csv  
├── survival_count.png  
├── gender_survival.png  
├── age_distribution.png  
├── class_survival.png  
├── correlation_heatmap.png  
└── README.md  

---

## How to Run the Project

1. Clone the repository

git clone https://github.com/Keerthishetty07/titanic-data-analysis.git

2. Navigate to the project folder

cd titanic-data-analysis

3. Install required libraries

pip install pandas matplotlib seaborn

4. Run the Python script

python titanic_analysis.py

---

## Key Insights
- Female passengers had a significantly higher survival rate than male passengers.
- Passengers in **first class** had better survival chances compared to second and third class passengers.
- Age distribution shows that many passengers were between **20 and 40 years old**.
- Passenger class and gender strongly influenced survival probability.

---

## Author
Keerthi  
B.Tech Data Science Student