# Hands-On Machine Learning

A structured, project-driven journey through machine learning — built alongside
*Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow* by Aurélien Géron.

This repository documents both my learning process and the real-world projects I build
along the way. It is designed to be useful to other learners and transparent to anyone
evaluating my technical growth.

> **Status:** Active — currently working through Part I (The Fundamentals of Machine Learning)

---

## What This Repo Is

Most ML repos on GitHub are either dumped notebooks with no explanation or polished
projects with no context. This one tries to be both honest and professional:

- **Notebooks** show my thinking process — not just the final answer
- **Projects** are end-to-end, from raw data to evaluation, with documented decisions
- **Visualizations** make patterns visible and build intuition
- **SQL work** bridges data engineering and analysis to the ML workflow

---

## Repository Structure

```
hands-on-machine-learning/
│
├── notebooks/              # Chapter-by-chapter exercises and experiments
│   ├── ch01_ml_landscape/
│   ├── ch02_end_to_end_project/
│   └── ...
│
├── projects/               # End-to-end ML projects (portfolio pieces)
│   └── (coming as learning progresses)
│
├── visualizations/         # Standalone charts, plots, and data stories
│
├── data/                   # Raw and processed datasets
│   ├── raw/
│   └── processed/
│
├── sql/                    # SQL queries for data analysis tasks
│
└── README.md
```

---

## Progress Tracker

### Part I — The Fundamentals of Machine Learning

| Chapter | Topic | Status | Key Concepts |
|---------|-------|--------|--------------|
| Ch 1 | The ML Landscape | 🔄 In Progress | Supervised/unsupervised, types of ML systems |
| Ch 2 | End-to-End ML Project | ⏳ Upcoming | Data pipelines, feature engineering, evaluation |
| Ch 3 | Classification | ⏳ Upcoming | Precision, recall, F1, confusion matrix |
| Ch 4 | Training Models | ⏳ Upcoming | Gradient descent, regularization |
| Ch 5 | Support Vector Machines | ⏳ Upcoming | Kernels, margin, SVM intuition |
| Ch 6 | Decision Trees | ⏳ Upcoming | Splitting criteria, overfitting |
| Ch 7 | Ensemble Learning | ⏳ Upcoming | Bagging, boosting, random forests |
| Ch 8 | Dimensionality Reduction | ⏳ Upcoming | PCA, manifold learning |

### Part II — Neural Networks and Deep Learning

| Chapter | Topic | Status |
|---------|-------|--------|
| Ch 10–19 | Deep Learning with Keras/TF | ⏳ Upcoming |

**Legend:** ✅ Complete · 🔄 In Progress · ⏳ Upcoming

---

## Projects

Projects are added as my understanding deepens. Each one is documented with:
- Problem statement and motivation
- Dataset source and description
- Approach and key decisions (with reasoning)
- Results and what I would improve

| Project | Domain | Techniques | Status |
|---------|--------|------------|--------|
| *(First project — coming after Ch 2–3)* | — | — | Planned |

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Core language |
| Scikit-learn | ML algorithms and pipelines |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Visualization |
| Jupyter Notebooks | Experimentation and documentation |
| SQL (SQLite / PostgreSQL) | Data querying and analysis |

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/asieducodes/hands-on-machine-learning.git
cd hands-on-machine-learning
```

### 2. Set up your environment

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Launch Jupyter

```bash
jupyter notebook
```

Then open any notebook from the `notebooks/` folder.

> A `requirements.txt` will be added as dependencies are confirmed.

---

## Notebook Conventions

To keep notebooks readable and reviewable, I follow these conventions:

- Each notebook starts with a **summary cell** — what the notebook covers and what I learned
- Code is broken into small, well-commented cells
- Key findings are written in markdown, not just printed to output
- Visualizations include axis labels, titles, and a short interpretation

---

## About Me

I am a Computer Engineering student at KNUST (Kwame Nkrumah University of Science and
Technology), building practical skills in machine learning, data analysis, and software
engineering.

- GitHub: [@asieducodes](https://github.com/asieducodes)
- Focus areas: Python, ML, data analysis, backend development

---

## Acknowledgements

- *Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow* — Aurélien Géron
- Scikit-learn, NumPy, Pandas, and Matplotlib open-source communities

---

*This repository is actively maintained and updated as I progress through the material.*