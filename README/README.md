# 🧠 AI Development Workflow Assignment

**Author:** Terry Nyambura  
**Course:** AI for Software Engineering  
**Duration:** 7 Days  
**Total Points:** 100  

---

## 📘 Overview

This repository contains the implementation and documentation for the **AI Development Workflow Assignment**.  
It demonstrates the complete **AI project lifecycle**, covering:

- Problem definition  
- Data generation & preprocessing  
- Model development & evaluation  
- Deployment considerations  
- Ethical and bias analysis  
- Reflection on challenges and improvements  

Two Jupyter notebooks are provided to illustrate real-world AI applications in education and healthcare domains.

---

## 🧩 Case Studies

### 1️⃣ Student Dropout Prediction System
**Goal:** Predict at-risk students in online learning environments to enable early interventions.  

**Key Highlights:**
- Synthetic student engagement data is generated automatically in the notebook.
- Model: `XGBoost Classifier`  
- Evaluation Metrics: Accuracy, Precision, Recall, F1-Score  
- Focus: Early identification, fairness in interventions, and actionable instructor insights.  

**Notebook:** `notebooks/student_dropout_prediction.ipynb`

---

### 2️⃣ Hospital Readmission Prediction System
**Goal:** Predict 30-day patient readmission risk after hospital discharge to improve healthcare quality and reduce costs.  

**Key Highlights:**
- Synthetic hospital data is generated within the notebook.
- Model: `Logistic Regression` (for interpretability and clinical trust)  
- Evaluation Metrics: Confusion Matrix, Precision, Recall, F1-Score  
- Focus: Ethical deployment, HIPAA compliance, and transparency in predictions.  

**Notebook:** `notebooks/hospital_readmission_prediction.ipynb`

---

## 🧠 Workflow Stages (CRISP-DM Framework)

1. **Problem Definition** – Define objectives, KPIs, and stakeholders.  
2. **Data Preparation** – Generate synthetic data, clean, normalize, and engineer features.  
3. **Modeling** – Train and tune machine learning models.  
4. **Evaluation** – Use metrics like Precision, Recall, and F1-score.  
5. **Deployment** – Discuss integration, scalability, and ethical implications.  
6. **Monitoring & Feedback** – Propose strategies for performance tracking and model retraining.

---

## ⚙️ How to Run the Project

### Prerequisites
Install Python (≥3.8) and required libraries:

```bash
pip install -r requirements.txt
