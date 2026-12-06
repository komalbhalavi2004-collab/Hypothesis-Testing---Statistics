# 📊 Hypothesis Testing in Machine Learning

## 📌 Project Overview
This project focuses on analyzing gender-based differences in student academic performance using statistical hypothesis testing.

The main objective is to determine whether the difference in average scores between male and female students is statistically significant or has occurred by chance.

The analysis is performed using Python and statistical techniques.

## 🎯 Objectives
- Analyze student performance based on gender.
- Calculate average scores and summary statistics.
- Visualize score distributions.
- Perform statistical hypothesis tests.
- Interpret p-values and statistical results.

## 🛠️ Technologies & Libraries Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## 📂 Dataset Information
The dataset contains **500 student records** with 3 columns:

| Column | Description |
|---|---|
| Gender | Male or Female |
| Score | Student examination score |
| Score_Category | Low, Medium, or High |

## 📈 Analysis Performed

### 1. Exploratory Data Analysis (EDA)
- Dataset overview
- Gender-wise score analysis
- Average score calculation
- Summary statistics

### 2. Data Visualization
- Bar Plot – Average scores by gender
- Strip Plot – Individual student scores

### 3. Statistical Hypothesis Testing

The following statistical tests were performed:

- **Independent T-Test:** Compares average scores between male and female students.
- **Z-Test:** Checks whether the overall sample mean differs from the assumed population mean of 70.
- **F-Test:** Compares score variances between male and female students.

## 📊 Key Results

| Analysis | Result |
|---|---|
| Total Students | 500 |
| Male Students | 244 |
| Female Students | 256 |
| Male Average Score | 74.90 |
| Female Average Score | 77.86 |
| T-Statistic | -3.3266 |
| T-Test P-Value | 0.000944 |
| Z-Statistic | 14.3527 |
| F-Statistic | 0.99344 |
| F-Test P-Value | 0.52029 |

## 🔍 Final Conclusion

- Female students achieved a higher average score (77.86) compared to male students (74.90).
- The Independent T-Test shows a statistically significant difference between the two groups because the p-value is less than 0.05.
- The Z-Test indicates that the overall average score is significantly different from the assumed population mean of 70.
- The F-Test indicates no statistically significant difference in score variance between male and female students.

## 📚 Key Learnings
- Understanding statistical hypothesis testing.
- Learning Null Hypothesis (H0) and Alternative Hypothesis (H1).
- Understanding p-values and significance levels.
- Performing T-Test, Z-Test, and F-Test using Python.
- Interpreting statistical results.
- Data visualization and statistical analysis.

## 👩‍💻 Author
**Komal Bhalavi**

Machine Learning & Data Science Student

