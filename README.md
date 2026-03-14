# Instructor Effectiveness Modeling (EdTech Case Study)

## Overview

This project analyzes instructor performance on an EdTech platform where the same course is delivered across multiple batches by different instructors.
Each batch contains learner outcome metrics, engagement indicators, and feedback ratings.

The goal of this project is to **define instructor effectiveness using available data and build a machine learning model that predicts instructor effectiveness tiers (Low, Medium, High).**

The focus of this analysis is **reasoning, feature engineering, and interpretation**, rather than achieving the highest possible model accuracy.

---

## Problem Context

In many EdTech platforms:

* Multiple instructors teach the same course across different batches
* An instructor may teach multiple batches over time
* Learner outcomes vary depending on engagement and teaching effectiveness

The company wants to better understand **which instructors are most effective** and what factors contribute to successful learning outcomes.

This project attempts to answer that question using historical batch-level data.

---

## Dataset Description

Each row in the dataset represents **one course batch**.

Multiple rows may belong to the same instructor.

### Identifier Columns

| Column        | Description                     |
| ------------- | ------------------------------- |
| batch_id      | Unique ID for each course batch |
| instructor_id | Unique instructor identifier    |
| course_id     | Identifier for the course       |

### Learner Outcome Metrics

| Column                | Description                                          |
| --------------------- | ---------------------------------------------------- |
| completion_rate       | Fraction of learners completing the course (0–1)     |
| dropout_rate          | Fraction of learners who dropped out (0–1)           |
| avg_score_improvement | Average improvement between pre- and post-assessment |
| avg_quiz_score        | Average quiz score for the batch                     |

### Engagement Metrics

| Column                     | Description                                      |
| -------------------------- | ------------------------------------------------ |
| avg_watch_time             | Normalized average video watch time (0–1)        |
| assignment_submission_rate | Fraction of learners submitting assignments      |
| forum_activity_rate        | Fraction of learners active on discussion forums |

### Feedback Metrics

| Column                 | Description                              |
| ---------------------- | ---------------------------------------- |
| avg_feedback_score     | Average learner feedback rating (1–5)    |
| feedback_response_rate | Fraction of learners submitting feedback |

---

## Methodology

The analysis follows a structured data science workflow.

### 1. Exploratory Data Analysis (EDA)

Initial exploration of the dataset to understand:

* Feature distributions
* Relationships between variables
* Correlations between engagement, outcomes, and feedback
* Missing values or anomalies

Visualization tools used:

* Matplotlib
* Seaborn

---

### 2. Defining Instructor Effectiveness

Since no predefined metric exists, an **Instructor Effectiveness Score** was designed using a weighted combination of key indicators:

* Course completion rate
* Dropout rate (negative influence)
* Score improvement
* Quiz performance
* Student engagement metrics
* Learner feedback ratings

This score represents the **overall teaching impact of an instructor across batches.**

The score is then converted into **three effectiveness tiers**:

* Low
* Medium
* High

---

### 3. Aggregating Batch-Level Data

Because instructors teach **multiple batches**, batch-level metrics are aggregated into **instructor-level features**.

Aggregation methods include:

* Mean values of metrics
* Standard deviation (to measure variability)
* Batch count per instructor

This step ensures that instructor performance reflects **consistent patterns across batches rather than single outliers.**

---

### 4. Machine Learning Model

A classification model is trained to predict instructor effectiveness tiers.

Algorithms explored include:

* Random Forest Classifier
* Logistic Regression
* Decision Tree

The final model uses **Random Forest** due to its ability to:

* Handle nonlinear relationships
* Capture interactions between features
* Provide feature importance insights

---

### 5. Model Evaluation

The model is evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

Special attention is given to **class imbalance and trade-offs between precision and recall.**

---

### 6. Feature Importance Analysis

Feature importance from the trained model helps identify:

* Which variables most influence instructor effectiveness
* How engagement and feedback metrics contribute to performance

These insights can help EdTech platforms **identify high-impact teaching behaviors.**

---

## Key Insights

The analysis suggests that:

* Higher **completion rates** strongly correlate with instructor effectiveness.
* Engagement metrics such as **assignment submission rate and watch time** significantly influence outcomes.
* **Learner feedback scores** are important indicators of teaching quality.
* Dropout rate negatively affects instructor performance evaluation.

These findings highlight the importance of **student engagement and satisfaction in measuring teaching effectiveness.**

---

## Limitations

This analysis has several limitations:

* Instructor effectiveness is estimated using proxy metrics rather than direct observation of teaching quality.
* Batch-level differences (student background, course difficulty) may influence outcomes.
* The dataset does not include contextual variables such as instructor experience or teaching style.

Therefore, the model should be viewed as **an analytical tool rather than a definitive evaluation system.**

---

## Potential Improvements

Additional data could improve this analysis:

* Instructor experience level
* Course difficulty ratings
* Student demographic information
* Teaching style indicators
* Long-term learner outcomes (job placement, certification success)

Including these variables could lead to **more robust instructor effectiveness modeling.**

---

## Ethical Considerations

While predictive models can help identify patterns, they should **not be used as the sole basis for instructor performance evaluation.**

Automated evaluations may:

* Penalize instructors teaching more difficult courses
* Reflect biases in learner feedback
* Overlook qualitative aspects of teaching

A fair evaluation system should combine **data-driven insights with human review.**

---

## Project Structure

```
instructor-effectiveness-modeling-edtech
│
├── Instructor_Effectiveness_Modeling.ipynb
├── data
│   └── instructor_batches.csv
├── README.md
└── requirements.txt
```

---

## Requirements

Install required libraries:

```
pip install pandas numpy scikit-learn matplotlib seaborn
```

---

## How to Run

1. Clone the repository
2. Place the dataset in the `data` folder
3. Open the notebook:

```
Instructor_Effectiveness_Modeling.ipynb
```

4. Run all cells sequentially.

---

## Author

Data Science / AI Content Specialist Internship Assignment

This notebook demonstrates:

* structured problem solving
* feature engineering
* machine learning fundamentals
* analytical reasoning in an EdTech context
