# U.S. Medical Insurance Costs Analysis

This project explores a U.S. medical insurance dataset using Python. The goal is to practice a clear data analysis workflow: loading the data, checking its structure, calculating summary statistics, comparing patient groups and visualizing patterns in medical insurance charges.

The dataset contains information for each patient on age, gender, body mass index (BMI), number of children, smoking status, region of residence and annual health insurance costs.

## Project goals

The analysis focuses on the following questions:

* What is the average age of the patients?
* How many male and female patients are included in the dataset?
* Which regions are represented in the dataset?
* What is the average yearly medical insurance charge?
* How can patient information be converted into dictionaries?
* Which factors are most strongly associated with higher insurance charges?

## Tools used

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git and GitHub

## Dataset

The dataset includes 1338 patients and 7 variables:

| Column | Description |
|---|---|
| `age` | Patient age |
| `sex` | Patient sex |
| `bmi` | Body Mass Index |
| `children` | Number of children/dependents |
| `smoker` | Smoking status |
| `region` | U.S. region |
| `charges` | Yearly medical insurance cost |

## Summary of analysis

The first part of the notebook covers basic exploration of the dataset, including dataset shape, column types, missing values and descriptive statistics.

The second part looks at patient demographics and insurance charges. I calculated the average age, counted the number of male and female patients, checked the regional distribution and calculated the average yearly charge.

The final part compares insurance charges across different groups, especially smokers and non-smokers, and uses visualizations to explore the relationships between charges, age, BMI, smoking status, sex, and region.

## Key findings

* The average patient age is about **39 years**.
* The dataset is almost balanced by sex: **676 male** patients and **662 female** patients.
* Patients are distributed fairly evenly across four regions, with the southeast region represented slightly more often.
* The average yearly medical insurance charge is about **$13270**, while the median is about **$9382**, indicating a right-skewed cost distribution.
* Smoking status appears to be the strongest factor associated with higher insurance charges. Smokers pay about **3.8 times more** on average than non-smokers.
* Age is also associated with higher charges, while BMI shows a weaker but still relevant relationship.

## Visualizations

The notebook includes visualizations for:

- Origin of the ptients
- Distribution of yearly mrdical insurance charges
- Average insurance charges by smoking status
- Distribution of charges by smoking status
- Insurance charges by age and smoking status
- Insurance charges by BMI and smoking status
- Average insurance charges by BMI category
- Average insurance charges by region
- Correlation between numeric variables

## Repository structure

```text
.
├── README.md
├── insurance.csv
├── us-medical-insurance-costs.ipynb
└── .gitignore
```

## How to run the notebook

Clone the repository and open the notebook in Jupyter:

```bash
git clone https://github.com/U30NK/Medical-insurance-data-analysis.git
cd Medical-insurance-data-analysis
jupyter notebook
```

The required Python libraries are:

```python
pandas
numpy
matplotlib
seaborn
```