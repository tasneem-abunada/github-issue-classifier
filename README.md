<div align="center">

# 🐛 GitHub Issue Classifier
### Automated NLP Triage & Machine Learning Pipeline

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Engineering-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-ML%20Models-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/NLP-TF--IDF%20Vectorization-009688?style=for-the-badge&logo=semanticweb&logoColor=white" />
  <img src="https://img.shields.io/badge/Google%20Colab-Environment-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" />
</p>

<p>
  <img src="https://img.shields.io/badge/Dataset-13%2C973%20Clean%20Issues-6f42c1?style=flat-square" />
  <img src="https://img.shields.io/badge/Split-80%25%20Train%20%7C%2020%25%20Test-0366d6?style=flat-square" />
  <img src="https://img.shields.io/badge/Milestone-Steps%201%20%26%202%20Completed-2ea44f?style=flat-square" />
</p>

</div>

---

## 🎯 Problem Statement & Motivation

> **Manual issue triaging does not scale.**  
> Active open-source repositories and engineering support teams receive hundreds of issues daily. Reading, interpreting, and tagging each issue manually introduces delays, inconsistent labeling, and developer fatigue.

**GitHub Issue Classifier** solves this bottleneck by transforming raw issue text (`title` + `body`) into weighted numerical representations (`TF-IDF`) and training supervised machine learning classifiers to automatically route issues into clear, actionable categories.

---

## 🧠 End-to-End Pipeline Architecture

```mermaid
flowchart LR
    A[("Raw Kaggle Dataset<br/>15,955 Issues")] --> B["🧹 Text & Label Cleaning<br/>Merge Title + Body<br/>Normalize Top 4 Labels"]
    B --> C["✂️ Stratified Split<br/>80% Train (11,178)<br/>20% Test (2,795)"]
    C --> D["🔤 TF-IDF Vectorizer<br/>5,000 Features<br/>English Stop-Words"]
    D --> E["🤖 Model Training<br/>Logistic Regression<br/>vs. Multinomial NB"]
    E --> F["📊 Evaluation & Error Analysis<br/>F1-Score & Confusion Matrix"]

    style A fill:#1e293b,stroke:#38bdf8,color:#fff
    style B fill:#1e293b,stroke:#818cf8,color:#fff
    style C fill:#1e293b,stroke:#a78bfa,color:#fff
    style D fill:#1e293b,stroke:#34d399,color:#fff
    style E fill:#1e293b,stroke:#fbbf24,color:#fff
    style F fill:#1e293b,stroke:#f472b6,color:#fff
```

---

## 📊 Dataset Breakdown & Preprocessing

The dataset is sourced from **[Kaggle — Helpdesk Tickets: High Quality GitHub Issue](https://www.kaggle.com/datasets/tobiasbueck/helpdesk-github-tickets)** (`a_github_issues_overview_dataset.csv`).

| Metric / Stage | Details | Count / Shape |
| :--- | :--- | :--- |
| 📥 **Raw Dataset** | Original rows and columns loaded via Pandas | `15,955 rows × 16 cols` |
| 🧼 **Label Normalization** | Lowercased & stripped `label_1`, removed `NaN`/empty values | `15,946 valid rows` |
| 🎯 **Target Filtering** | Focused on top 4 well-defined classes (`bug`, `enhancement`, `documentation`, `good first issue`) | `13,973 clean records` |
| 🏋️ **Training Set (80%)** | Stratified subset used to fit `TF-IDF` and train classifiers | `11,178 issues` |
| 🧪 **Testing Set (20%)** | Unseen hold-out set for unbiased model evaluation | `2,795 issues` |
| 🔢 **Feature Space** | `TfidfVectorizer(max_features=5000, stop_words="english")` | `5,000 TF-IDF features` |

> [!NOTE]
> **Why isn't the `.csv` file stored directly in this repository?**  
> `a_github_issues_overview_dataset.csv` is ~27 MB, exceeding GitHub's 25 MB browser upload threshold. Keeping the repository lightweight ensures fast cloning while loading the dataset directly from Kaggle into Google Colab during execution.

---

## 🗺️ Project Roadmap & Execution Status

| Phase | Module | Key Deliverables | Status |
| :--- | :--- | :--- | :---: |
| **Phase 1** | **Data Exploration** | Shape inspection, column schema verification, missing value audit, sample inspection | ✅ Done |
| **Phase 2** | **Preprocessing & Splitting** | `title` + `body` concatenation, label cleaning, top-4 filtering, stratified 80/20 split, `TF-IDF` | ✅ Done |
| **Phase 3** | **Model Training** | Baseline (`LogisticRegression` with balanced weights) & comparative model (`MultinomialNB`) | 🔄 In Progress |
| **Phase 4** | **Evaluation & Insights** | `Accuracy`, `Precision`, `Recall`, `F1-Score`, `Confusion Matrix`, and error case analysis | ⏳ Pending |

---

## ⚡ Quickstart Guide (Google Colab)

1. **Download Dataset:** Get `a_github_issues_overview_dataset.csv` from [Kaggle](https://www.kaggle.com/datasets/tobiasbueck/helpdesk-github-tickets).
2. **Open Notebook:** Upload `project.ipynb` to [Google Colab](https://colab.research.google.com/).
3. **Attach Dataset:** Upload `a_github_issues_overview_dataset.csv` to the Colab session storage (`Files` sidebar).
4. **Execute Pipeline:** Click **Runtime → Run all** to reproduce preprocessing, vectorization, and model evaluation.

---

## 👥 Contributors

<div align="center">

| Role | Team Member | University ID | Assigned Scope |
| :---: | :--- | :---: | :--- |
| **Lead / Member 1** | **Tasneem Mazen Abu Nada** | `2320230959` | Phase 1 & Phase 2 (EDA, Cleaning, TF-IDF Pipeline) |
| **Member 2** | *To be updated* | — | Phase 3 & Phase 4 (Model Training & Comparison) |
| **Member 3** | *To be updated* | — | Phase 3 & Phase 4 (Metrics, Visualization & Error Analysis) |

</div>
