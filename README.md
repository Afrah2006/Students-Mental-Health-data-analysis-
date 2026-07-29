# Understanding the Factors Behind Student Well-Being and Academic Success

> An exploratory data analysis investigating the relationships between mental health,
> lifestyle habits, and academic performance across 10,000 university students.

---

## Overview

University students face increasing academic pressure, financial stress, and mental health
challenges. This project investigates how lifestyle behaviors, psychological well-being,
and academic factors relate to student performance and dropout risk  using a structured
exploratory data analysis pipeline built entirely in Python.

This is the first project in a portfolio series. The cleaned and engineered dataset
produced here will serve as the foundation for the next project: predicting dropout risk
and academic performance using supervised machine learning models.

---

## Research Questions

1. Which factors are most strongly associated with academic performance?
2. How do stress, anxiety, and burnout vary across different student groups?
3. What distinguishes students at high dropout risk from those at low risk?
4. Which lifestyle habits appear to contribute to better mental health?

---

## Key Findings

- **Study time is the primary driver of academic performance.** Daily study hours is the
  only variable with a meaningful correlation with grades (r = 0.36). Mental health
  variables, sleep, and social support show near-zero correlations with academic
  performance.

- **Student mental health is overwhelmingly shaped by stress.** Stress level alone
  correlates with the mental health index at r = -0.95, dominating all other factors.
  Mental health in this dataset is defined by the absence of psychological burden more
  than the presence of positive habits.

- **Sleep quality is the most actionable lifestyle factor.** Poor sleepers average a
  mental health index of 6.65, compared to 7.5 for students sleeping more than 8 hours
  — a consistent and reliable difference across the full sample.

- **Dropout risk is stress-driven, not performance-driven.** High-risk students cluster
  tightly around a stress level of 7.5 with almost no overlap with low-risk students
  (median ~3.7). Academic performance shows virtually no correlation with dropout risk
  (r = -0.01).

---

## Visualizations

### Figure 5 — Study Hours vs Academic Performance
![Study Hours vs Academic Performance](output/fig05_study_hours_vs_academic_performance.png)

### Figure 8 — Stress Level by Dropout Risk
![Stress Level by Dropout Risk](output/fig08_stress_level_by_dropout_risk.png)

### Figure 9 — Sleep Quality and Mental Health
![Sleep Quality and Mental Health](output/fig09_sleep_quality_and_mental_health.png)

### Figure 11 — Correlation Matrix
![Correlation Matrix](output/fig11_correlation_heatmap.png)

---

## Project Structure

```
student-wellbeing-eda/
├── data/
│   └── student_data.csv          # Raw dataset
├── output/
│   └── 12 figures                 # All saved visualizations (fig01–fig12)
├── notebook.ipynb                # Full analysis notebook
├── requirements.txt              # Python dependencies
└── README.md
```

---

## Technologies Used

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0-lightblue?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-1.24-blue?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-teal)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

## Skills Demonstrated

- Data loading, inspection, and quality assessment
- Data cleaning with documented decisions (missing values, duplicates)
- Feature engineering (`study_category`, `sleep_quality`, `screen_category`, `wellness_score`, `high_performer`)
- Exploratory data analysis across demographic, academic, mental health, and lifestyle dimensions
- Statistical summarization (means, medians, correlations, grouped statistics)
- Data visualization and storytelling with Matplotlib and Seaborn (12 figures)
- Correlation analysis and interpretation
- Markdown documentation throughout the notebook
- Reproducible analysis with fixed random seed sampling
- Version control with Git

---

## How to Run

**1. Clone the repository**
```bash
git clone https://github.com/your-username/student-wellbeing-eda.git
cd student-wellbeing-eda
```

**Download the dataset from the link and put it in data folder**
https://www.kaggle.com/datasets/sharmajicoder/student-mental-health-and-burnout?resource=download&select=student_mental_health_burnout_1M.csv


**2. Create and activate a virtual environment**
```bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Launch Jupyter and open the notebook**
```bash
jupyter notebook notebook.ipynb
```

**5. Run all cells**

In Jupyter: `Kernel → Restart & Run All`

> Note: A random sample of 10,000 rows is drawn from the full 1,000,000-row dataset
> using `random_state=42` to ensure reproducibility. Every run produces identical results.

---

## Dataset

| Property | Detail |
|---|---|
| Source | Kaggle |
| Rows | 1,000,000 (10,000 sampled for analysis) |
| Columns | 20 |
| Target variables | `academic_performance`, `mental_health_index`, `dropout_risk` |

**Column groups:**

| Group | Columns |
|---|---|
| Demographics | `age`, `gender`, `academic_year` |
| Academic | `study_hours_per_day`, `exam_pressure`, `academic_performance` |
| Mental health | `stress_level`, `anxiety_score`, `depression_score`, `burnout_score`, `mental_health_index` |
| Lifestyle | `sleep_hours`, `physical_activity`, `screen_time`, `internet_usage` |
| Social / Financial | `social_support`, `financial_stress`, `family_expectation` |
| Risk | `risk_level`, `dropout_risk` |

---

## Limitations

- Correlation does not imply causation — all relationships identified are associative.
- The dataset shows strong indicators of being synthetically generated (near-perfect group balance, clean distributions), which may limit real-world generalizability.
- Self-reported variables (stress, sleep, study hours) are subject to measurement bias.
- No longitudinal component — each student appears once, so individual change over time is invisible.
- Dataset collection methodology and source population are unknown, introducing possible sampling bias.

---

## What's Next

This project is part of an ongoing portfolio series. The next project will apply supervised
machine learning models — including logistic regression, decision trees, and random forests
— to predict **dropout risk** and **academic performance** using the cleaned and engineered
features developed here.The highly expected approach is to collect real data from students to make the results more natural, this analysis is more a learning approach then a real research journey to practice different technologies mentioned above.


---

## Author

**Your Name**
- GitHub: [@Afrah2006 ](https://github.com/Afrah2006 )
