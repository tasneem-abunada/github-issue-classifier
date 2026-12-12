# 🐛 GitHub Issue Classifier (NLP & Machine Learning)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML%20Pipeline-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Progress-Steps%201%20%26%202%20Done-2EA44F?style=for-the-badge)

> **Automated triage of software engineering issues using TF-IDF text representation and supervised classification models.**

---

## 📌 Project Overview

Software engineering teams and support pipelines receive high volumes of GitHub issues daily. Manual labeling is slow, repetitive, and prone to inconsistency.  
This project builds an **NLP classification pipeline** that reads an issue's `title` and `body` and predicts its category automatically to speed up issue routing and team workflows.

---

## 🗂️ Dataset Information

* **Source:** Kaggle — *Helpdesk Tickets - High Quality Github Issue* (`a_github_issues_overview_dataset.csv`)
* **Raw Size:** `15,955` rows × `16` columns
* **Target Labels:** Normalized from `label_1` and filtered to the top 4 clear categories:
  * `bug`
  * `enhancement`
  * `documentation`
  * `good first issue`
* **Cleaned Dataset:** `13,973` valid records after removing empty labels/texts

> **Note on Dataset File:** Due to GitHub's 25 MB web upload limit for raw files, `a_github_issues_overview_dataset.csv` (~27 MB) is loaded directly inside Google Colab during execution rather than committed to the repository.

---

## 🛠️ Tech Stack & Architecture

| Component | Tool / Technique | Role in Pipeline |
| :--- | :--- | :--- |
| 📊 **Data Handling** | `Pandas` | Loading, inspecting missing values, merging text, filtering labels |
| 🔤 **Feature Extraction** | `TF-IDF Vectorizer` | Converts text into weighted numerical features (`max_features=5000`, English stop words removed) |
| ✂️ **Train / Test Split** | `train_test_split` | Stratified `80%` train (`11,178`) / `20%` test (`2,795`) split (`random_state=42`) |
| 🤖 **Modeling & Eval** | `Scikit-Learn` | Baseline & comparative models, metrics, confusion matrix, and error analysis |

---

## 🚀 Workflow & Current Progress

- [x] **Step 1 — Data Exploration:** Inspected dataset shape (`15,955 × 16`), column structure, missing values, and sample records.
- [x] **Step 2 — Preprocessing & Vectorization:**
  - Merged `title` + `body` into a unified `text` field.
  - Cleaned and lowercased `label_1`, filtering to top 4 categories (`13,973` rows).
  - Split data (`80/20` stratified) and fit `TF-IDF` (`5,000` features).
- [ ] **Step 3 — Model Training & Comparison:** Train baseline model (e.g., `LogisticRegression`) and compare against a second model (e.g., `MultinomialNB`).
- [ ] **Step 4 — Evaluation, Visualization & Error Analysis:** Compute `Accuracy`, `Precision`, `Recall`, and `F1-score`, plot confusion matrix/charts, and inspect real prediction successes & mistakes.

---

## ▶️ How to Run in Google Colab

1. Open `project.ipynb` in **Google Colab**.
2. Upload `a_github_issues_overview_dataset.csv` to the Colab session storage (Files panel).
3. Run the cells sequentially from top to bottom.

---

## 👥 Team Members

* **Member 1:** Tasneem Mazen Abu Nada (`ID: 2320230959`) — *Steps 1 & 2 (Exploration, Preprocessing & TF-IDF Split)*
* **Member 2:** *(To be added)* — *Steps 3 & 4*
* **Member 3:** *(To be added)* — *Steps 3 & 4*
