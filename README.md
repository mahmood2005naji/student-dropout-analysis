# Student Dropout & Academic Success: Data Analysis

What is linked to students dropping out of higher education? This project analyzes **4,424 students** and uses **only Python** (pandas, seaborn, matplotlib, scipy).

> Notebook: [`student_dropout_eda.ipynb`](student_dropout_eda.ipynb)

## Dataset

[Predict Students' Dropout and Academic Success](https://www.kaggle.com/datasets/thedevastator/higher-education-predictors-of-student-retention) (Kaggle). Each student has demographic, financial and academic information, and a `Target` with three outcomes: `Dropout`, `Enrolled`, `Graduate`.

The data file is **not included** in this repository. See "How to run" below.

## Questions

1. What is the overall dropout rate?
2. Does dropout differ by gender?
3. How do financial factors (scholarship, tuition fees, debt) relate to dropout?
4. What is the relationship between age at enrollment and dropout?
5. Is first-semester performance an early-warning indicator?
6. Which variables are most strongly linked to dropout?

## Key findings

| Factor | Higher dropout | Lower dropout |
|---|---|---|
| Tuition fees | Overdue: **86.6%** (528 students) | Paid: 24.7% |
| 1st semester passed courses | 0 courses: **79.4%** (718 students) | 5 or more: 12.8% |
| Age at enrollment | Over 25: **55.9%** | 22 or younger: 22.7% |
| Debt | Debtors: **62.0%** | Not debtors: 28.3% |
| Gender | Male: **45.1%** | Female: 25.1% |
| Scholarship | No scholarship: **38.7%** | Scholarship: 12.2% |

- Overall dropout rate: **32.1%** (1,421 students). Graduated: 49.9%. Still enrolled: 17.9%.
- Dropout falls steadily as first-semester passed courses increase: 79.4% → 71.4% → 42.3% → 13.8% → 10.6%.
- Overdue tuition fees showed the strongest link among the categorical variables (Cramér's V = 0.43), followed by scholarship (0.30) and debt (0.24).
- All differences are statistically significant (Chi-square and Mann-Whitney tests, p < 0.05).

### Charts

![Student outcomes](01_student_outcomes.png)
![Financial factors](02_financial_factors.png)
![Dropout rate by first-semester passed courses](03_first_semester_dropout.png)

## Recommendations

1. Early-warning system after the first semester for students who passed few courses.
2. Early financial support for students with overdue fees, before late payment becomes withdrawal.
3. Targeted support for the highest-risk groups: older students, male students, and students without a scholarship.

## Limitations

- Data comes from one institution, so results may not apply to others.
- These are correlations, not causes. Overdue fees may be a result of dropping out, not only a reason for it.
- Second-semester data is partly a consequence of dropout (many dropouts left before it ended), so the first semester is the realistic early-warning signal.
- `Enrolled` students have not finished yet, so their final outcome may change.
- The effect of the course (degree program) was not examined and may explain part of the gender and age differences.

## How to run

1. Clone this repository.
2. Install the libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Download `dataset.csv` from the [Kaggle page](https://www.kaggle.com/datasets/thedevastator/higher-education-predictors-of-student-retention) (a free Kaggle account is needed).
4. Put the file on your Desktop, or change `DATA_PATH` in the notebook to where the file is.
5. Open the notebook and run all cells:
   ```bash
   jupyter notebook student_dropout_eda.ipynb
   ```

## What I did

- Checked data quality (missing values, duplicates) and cleaned the data.
- Exploratory analysis with tables and charts.
- Statistical tests: Chi-square with Cramér's V (effect size) and Mann-Whitney U.
- Wrote the findings, recommendations and limits of the analysis.

## Next steps

- Interactive dashboard in Power BI or Tableau from the cleaned data.
- Analysis by course after mapping the codes to names from the dataset documentation.

## Author

**Mahmood Naji**: data analysis student and Python trainer.
