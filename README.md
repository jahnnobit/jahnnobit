<div align="center">

<img src="assets/banner.svg" width="100%" alt="Jahnnobi Talukdar — Data Analyst and Machine Learning, healthcare and life sciences" />

# Jahnnobi Talukdar

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&pause=1000&color=2F81F7&center=true&vCenter=true&width=720&height=55&lines=Data+Analyst+%E2%86%92+Machine+Learning;Turning+messy+datasets+into+clear+decisions;Predictive+analytics+for+healthcare+%26+life+sciences;Models+built+to+be+understood%2C+not+just+accurate)](https://github.com/jahnnobit)

<a href="https://www.linkedin.com/in/jahnnobi-talukdar-261b53285/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:jahnnobit@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://github.com/jahnnobit"><img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub"></a>

</div>

---

### About

- 🔬 Data analysis and machine learning for **healthcare, clinical and life-sciences data**
- 🧪 I work from **a dated, traceable data snapshot** through to a dashboard someone can act on
- 📏 Validation first: grouped cross-validation, honest baselines, and a leakage check on every model
- 📊 I make models **legible** — if the result is weak, the README says so
- 🌱 Currently deepening **SQL, predictive analytics and graph data models** for digital health
- 📫 Reach me at **jahnnobit@gmail.com**

---

### Tech Stack

**Languages**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white" alt="SQL">
</p>

**Data &amp; ML**
<p>
  <img src="https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white" alt="SciPy">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white" alt="Jupyter">
</p>

**Visualisation &amp; Apps**
<p>
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white" alt="Plotly">
  <img src="https://img.shields.io/badge/Dash-008DE4?style=flat&logo=plotly&logoColor=white" alt="Dash">
  <img src="https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=python&logoColor=white" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-4C8CBF?style=flat&logo=python&logoColor=white" alt="Seaborn">
</p>

**Data Stores &amp; Tools**
<p>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Git%20LFS-F64935?style=flat&logo=git&logoColor=white" alt="Git LFS">
  <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white" alt="VS Code">
</p>

---

### Projects

#### 🧬 [Enzyme Variant Browser](https://github.com/jahnnobit/enzyme-variant-browser)
`Python` · `scikit-learn` · `Flask` · `SQLite` · `pytest`
- 48,931 published enzyme mutations from the UniProt API (10,257 proteins, 1,492 organisms), held in a dated read-only snapshot so every figure traces to one download
- Rule-based labelling of curator free text, with negations resolved first — "no loss of activity" is not a loss
- Grouped cross-validation by protein: gradient boosting reaches **0.718 ± 0.007 ROC-AUC** against a hand-written biochemistry baseline at 0.663 (+0.055, p < 0.001, corrected resampled t-test)
- Grouping matters — an ordinary split inflates random forest by 0.057 ROC-AUC. The honest number is the one reported

#### 🧾 [Clinical Trial Oversight Toolkit](https://github.com/jahnnobit/Clinical_Data)
`Python` · `Dash` · `pandas` · `pytest`
- **Portfolio monitor:** 1,937 EU Phase 3 oncology trials from the ClinicalTrials.gov API v2, saved as a dated snapshot with the exact query and registry date
- **Study data quality review:** 20 edit checks over CDISC pilot SDTM data (DM, AE, VS, LB), with a query log and database-lock readiness
- Both levels — across the portfolio and inside one study — share a single interactive dashboard

#### 🩺 [Breast Cancer Analysis Dashboard](https://github.com/jahnnobit/BreastCancer-Analysis-Dashboard)
`Python` · `Plotly Dash` · `scikit-learn` · `pytest`
- Interactive exploration of the WDBC diagnostic dataset: malignant vs benign comparison, PCA and class-separation statistics
- Models validated over 50 folds (5-fold, repeated 10×) with nested tuning; logistic regression reaches **0.995 ± 0.005 ROC-AUC** at 0.958 recall
- A threshold slider makes the real trade-off visible: pushing for 98% recall cuts precision from 98.6% to 87.6%
- Optional SHAP panel explains each prediction; the app degrades gracefully when SHAP is not installed

#### 🏠 [German Real Estate AI Predictor](https://github.com/jahnnobit/German-housing-project) · [live app](https://german-housing-project-ayqygnohbugidfpzuttxrx.streamlit.app/)
`Python` · `scikit-learn` · `Streamlit` · `Git LFS`
- Rental-price prediction trained on 270,000+ listings across Germany
- Managed a 285 MB dataset with Git LFS; full pipeline from preprocessing → modelling → deployment
- Deployed Streamlit app with side-by-side city comparison and a deal evaluator

---

### How I turn data into decisions

```mermaid
flowchart LR
    A[Dated data snapshot] --> B["Clean & validate"]
    B --> C[Exploratory analysis]
    C --> D["Baseline -> model -> test"]
    D --> E[Interactive dashboard]
    E --> F[Decision]
    C -. new questions .-> B
    D -. "leakage / underfit" .-> C
```

```python
class JahnnobiTalukdar:
    role     = "Data Analyst / ML"
    domain   = "healthcare, clinical & life-sciences data"
    toolbox  = ["Python", "pandas", "scikit-learn", "SQL", "Plotly/Dash", "Flask"]
    believes = "a model no one can read is a model no one will trust"

    def workflow(self, messy_data):
        clean    = self.wrangle(messy_data)      # nulls, types, outliers
        insight  = self.explore(clean)           # EDA, stats, correlations
        baseline = self.simplest_thing(clean)    # the bar the model must clear
        model    = self.fit(clean)               # grouped CV, leakage check
        return self.explain(model, baseline, insight)
```
