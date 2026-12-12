<!-- Animated Header Banner -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=210&section=header&text=GitHub%20Issue%20Classifier&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Automated%20NLP%20Triage%20%26%20Machine%20Learning%20Pipeline&descAlignY=60&descSize=17&animation=fadeIn" width="100%" />
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Engineering-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-ML%20Models-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/NLP-TF--IDF%20Vectorization-009688?style=for-the-badge&logo=semanticweb&logoColor=white" />
  <img src="https://img.shields.io/badge/Google%20Colab-Environment-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Dataset-13%2C973%20Clean%20Issues-6f42c1?style=flat-square" />
  <img src="https://img.shields.io/badge/Split-80%25%20Train%20%7C%2020%25%20Test-0366d6?style=flat-square" />
  <img src="https://img.shields.io/badge/Milestone-Steps%201%20%26%202%20Completed-2ea44f?style=flat-square" />
</p>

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
