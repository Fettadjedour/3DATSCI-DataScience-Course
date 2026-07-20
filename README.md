# Big Data Advanced Analytics & Data Science Fundamentals
### Formation 3DATSCI / E3DAD — 14 heures | 2 jours | 10 modules

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Sklearn](https://img.shields.io/badge/Scikit--learn-1.7-red?logo=scikit-learn)
![XGBoost](https://img.shields.io/badge/XGBoost-3.2-green)
![IBM](https://img.shields.io/badge/IBM-Data%20Science%20Certificate-054ADA?logo=ibm)
![License](https://img.shields.io/badge/Licence-MIT-lightgrey)

> Cours base sur l'IBM Data Science Professional Certificate (Coursera).  
> Pipeline complet : EDA → Preprocessing → Machine Learning → SHAP (EU AI Act 2026).

---

## Structure du repo

```
3DATSCI-DataScience-Course/
├── data/
│   └── IBM_HR_Attrition.csv          # Dataset principal (1470 employes, 35 features)
├── notebooks/
│   ├── Seance_1_Fondamentaux.ipynb   # Jour 1 — Python, Pandas, NumPy, CRISP-DM
│   └── Seance_2_IBM_HR_Analytics.ipynb  # Jour 2 — Pipeline ML complet
├── slides/                            # Supports de cours (.pptx)
├── guides/                            # Guide pedagogique (.docx)
├── requirements.txt                   # Dependances Python
└── README.md
```

---

## Programme

### Jour 1 — Fondamentaux Data Science (7h)

| Horaire | Module | Contenu |
|---------|--------|---------|
| 09h00 | Modules 01+02 | Data Science & Outils (intro condensee) |
| 09h30 | Module 03 | Methodologie CRISP-DM appliquee IBM HR |
| 10h15 | Module 04 | Python revision rapide |
| 10h35 | Pause | |
| 10h50 | Module 07 | Data Analysis with Python — EDA IBM HR |
| 13h30 | Pause dejeuner | |
| 14h30 | Module 07 (suite) | Visualisation, t-tests, correlations |
| 15h30 | Mini-challenge EDA | Travail en groupes |
| 16h30 | Correction + bilan | Preparation Jour 2 |

### Jour 2 — Projet IBM HR Analytics (7h)

| Horaire | Activite |
|---------|----------|
| 09h00 | Demo formateur — notebook complet |
| 10h30 | Lab guide — notebook a trous |
| 13h30 | Lab autonome — mini-challenges groupes |
| 15h15 | Restitution + conclusions CRISP-DM |

---

## Dataset — IBM HR Analytics

| Parametre | Valeur |
|-----------|--------|
| Lignes | 1470 employes |
| Features | 35 colonnes |
| Target | Attrition (Yes/No) — 12.7% positif |
| Source | Synthetique, base sur IBM HR Analytics |

---

## Resultats obtenus (Seance 2)

| Modele | AUC-ROC | F1 (Yes) |
|--------|---------|----------|
| Logistic Regression | **0.845** | 0.446 → 0.494* |
| Random Forest | 0.785 | 0.394 |
| XGBoost | 0.799 | 0.364 |

*F1 apres tuning du seuil de decision

---

## Installation

```bash
git clone https://github.com/<votre-username>/3DATSCI-DataScience-Course.git
cd 3DATSCI-DataScience-Course
pip install -r requirements.txt
jupyter notebook
```

Ouvrir `notebooks/Seance_1_Fondamentaux.ipynb` pour commencer.

---

## Prerequis etudiants

- Python de base (variables, boucles, fonctions)
- Notions de statistiques descriptives
- Compte GitHub (creer avant le Jour 1)

---

## Veille Technologique 2026

Ce cours integre les tendances actuelles du domaine :

- **IA Agentique** — AutoGPT, LangChain, CrewAI
- **LLMs + Data Science** — GitHub Copilot, IBM Watsonx
- **Polars vs Pandas** — nouveau standard production
- **EU AI Act 2026** — systemes RH = haut risque, SHAP obligatoire
- **XAI** — Explainable AI, conformite legale
- **MLOps** — Evidently AI, FastAPI, monitoring drift

---

## Sources Officielles

- [IBM Data Science Certificate — Coursera](https://www.coursera.org/professional-certificates/ibm-data-science)
- [IBM Watson Studio](https://dataplatform.cloud.ibm.com/docs/content/wsj/getting-started/welcome.html)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [EU AI Act](https://artificialintelligenceact.eu/)

---

## Formateur

**Fetta Sizine** — Formatrice Data & IA  
Contact : fetta.sizine94@gmail.com

---

*Licence MIT — Libre d'utilisation a des fins pedagogiques*
