# 📚 Student Habits & Performance Analysis

A data science project that explores how student lifestyle habits — such as study hours, sleep, social media usage, and more — affect academic performance. The analysis uses Python, pandas, and machine learning to uncover meaningful patterns in student behavior and predict exam scores.

---

## 📁 Project Structure

```
Student-Performance-/
│
├── notebook.ipynb                   # Main Jupyter Notebook with full analysis
├── student_habits_performance.csv   # Dataset (1000 student records)
└── README.md
```

---

## 📊 Dataset

**File:** `student_habits_performance.csv`  
**Records:** 1,000 students  

The dataset captures a wide range of student habits and lifestyle factors alongside their academic outcomes. Key features include:

| Feature | Description |
|---|---|
| `study_hours_per_day` | Daily hours spent studying |
| `sleep_hours` | Average sleep per night |
| `social_media_hours` | Time spent on social media daily |
| `netflix_hours` | Time spent on streaming/entertainment |
| `attendance_percentage` | Class attendance rate |
| `mental_health_rating` | Self-reported mental health score |
| `exercise_frequency` | Weekly exercise sessions |
| `exam_score` | Final exam score (target variable) |

---

## 🔍 Analysis Overview

The notebook covers an end-to-end data science pipeline:

1. **Data Loading & Exploration** — Initial inspection, shape, data types, and summary statistics
2. **Data Cleaning** — Handling missing values, fixing column inconsistencies
3. **Exploratory Data Analysis (EDA)** — Distribution plots, correlation heatmaps, and habit-vs-score comparisons
4. **Feature Engineering** — Selecting and preparing relevant features for modeling
5. **Model Building** — Training regression/classification models to predict exam performance
6. **Model Evaluation** — Assessing accuracy, error metrics, and model performance

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Environment:** Jupyter Notebook
- **Libraries:**
  - `pandas` — Data manipulation
  - `numpy` — Numerical operations
  - `matplotlib` / `seaborn` — Data visualization
  - `scikit-learn` — Machine learning models & evaluation

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/EshaanSabharwal/Student-Performance-.git
cd Student-Performance-
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Launch the notebook
```bash
jupyter notebook notebook.ipynb
```

---

## 💡 Key Insights

- Students with higher study hours and consistent attendance tend to score significantly better.
- Excessive social media and Netflix usage correlates negatively with exam performance.
- Mental health and sleep quality are important factors that influence academic outcomes.

---

## 👤 Author

**Eshaan Sabharwal**  
[GitHub Profile](https://github.com/EshaanSabharwal)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
