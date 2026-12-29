<div align="center">

<img src="assets/banner.svg" width="100%" alt="Jahnnobi Talukdar — Data Analyst and Machine Learning, healthcare and life sciences" />

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2DD4A7&center=true&vCenter=true&width=760&height=50&lines=Machine+learning+for+healthcare+and+life+sciences;Baselines+first%2C+then+a+model+that+has+to+beat+them;Grouped+validation%2C+leakage+checks%2C+honest+numbers;If+the+result+is+weak%2C+the+README+says+so)](https://github.com/jahnnobit)

<a href="https://portfolio-site-iota-lake.vercel.app/en"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/jahnnobi-talukdar-261b53285/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:jahnnobit@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>

</div>

---

## About

I studied **biochemistry, biotechnology and genetics**, then took an **M.Sc. in Data Science
(Digital Health)** — because the interesting questions in biology are now data questions.

What that looks like in practice:

- 🧬 I work on **protein, clinical and healthcare data**, from a dated, traceable snapshot through to an app someone can use
- 📏 Every model is measured against **a baseline that doesn't learn** — a dummy classifier, or rules a scientist could apply by hand
- 🔒 **Grouped cross-validation and leakage checks**, because a split that lets a model recognise something it has seen is not a test
- 📉 I publish the number that survives the honest test, not the flattering one
- 🧾 Every repository ends with a **limitations section**

<br>

## Tech

<div align="center">

**Languages & data**

[![Skills](https://skillicons.dev/icons?i=python,r,sqlite,postgres&perline=4)](https://skillicons.dev)

**Machine learning, apps & infrastructure**

[![Skills](https://skillicons.dev/icons?i=sklearn,flask,streamlit,docker,git,github,githubactions,vscode&perline=8)](https://skillicons.dev)

<sub>pandas · NumPy · SciPy · Plotly Dash · Matplotlib · Seaborn · pytest · ruff · Neo4j · Cypher · Azure (Bicep) · Power BI · Tableau · LLM APIs</sub>

</div>

<br>

## Selected work

### 🧬 [Enzyme Variant Browser](https://github.com/jahnnobit/enzyme-variant-browser)

**Can machine learning beat plain biochemistry at predicting which mutations break an enzyme?**
Yes — but by less than it first appears.

`Python` · `scikit-learn` · `Flask` · `SQLite` · `pytest`

| | Grouped by protein | Independent clinical variants |
|---|---|---|
| Biochemistry rules (no fitting) | 0.663 ± 0.009 | 0.638 |
| Best model | **0.718 ± 0.007** | **0.688** |

- **48,931** single substitutions from **10,257** UniProt enzymes across 1,492 organisms, in a dated read-only snapshot so every figure traces to one download
- Curator free text turned into labels by **18 ordered rules**; negations resolved first, so "no loss of activity" is not a loss. 55% stayed ambiguous and were dropped rather than guessed
- **Externally validated** on 3,695 clinical variants (humsavar) in 450 enzymes never seen in training. The score falls, the simplest model travels furthest, and the decision threshold has to be chosen again for the new population
- An ordinary split inflates random forest by **0.057** through protein memorisation — and the single strongest feature turned out to be a curator annotation, not a measurement. Both are written up as warnings, not wins
- Labels shuffled 100× as a leak check: ROC-AUC fell to 0.500. 109 tests

### 🩺 [Breast Cancer Classification Dashboard](https://github.com/jahnnobit/BreastCancer-Analysis-Dashboard)

**What a careful evaluation looks like when the easy answer is 0.99.**

`Python` · `Plotly Dash` · `scikit-learn` · `pytest`

- Four classifiers over **50 held-out folds** (5-fold, repeated 10×) with **nested** tuning; logistic regression reaches **0.995 ± 0.005** ROC-AUC at 0.958 recall, against a 0.500 baseline
- A paired **corrected resampled t-test** shows the apparent winner is noise (p = 0.82) — and the original single split had ranked the *weakest* model first
- Threshold tuned for 98% recall: missed cancers fall from 9.0 to 5.1 per 569 cases, precision falls from 98.6% to 87.6%. The trade-off is a slider, not a hidden default
- Calibration curves, learning curves, SHAP, and a label-shuffle leak check

### 🧾 [Clinical Trial Oversight Toolkit](https://github.com/jahnnobit/Clinical_Data)

**Two levels of oversight: across a portfolio, and inside one study.**

`Python` · `Dash` · `pandas` · `pytest`

- **1,937** EU Phase 3 oncology trials from the ClinicalTrials.gov API, saved as a dated snapshot with the exact query and registry date
- **20 edit checks** over CDISC pilot SDTM data (DM, AE, VS, LB) flagging **267** issues, with a query log and database-lock readiness
- Profiling before rules: 412 completion dates have a month but no day, and are kept as registered rather than invented

### 🎓 [Teach It Back — master's thesis](https://github.com/jahnnobit/Master-Thesis)

**Does explaining it back help you remember it?**

`Python` · `Streamlit` · `LLM APIs` · `Turso/libSQL`

- Quizzes a student, asks them to teach the answer back, then re-tests **five days later** to measure what stayed
- **Two different models by design:** one drafts the quiz, a second audits it at temperature 0 and rewrites any question that fails a check — a model is a poor judge of its own questions
- Retention compared across study modes with **Cohen's d**, captioned *"directional, not conclusive"* whenever a group has fewer than five sessions

### 🏠 [German Real Estate AI Predictor](https://github.com/jahnnobit/German-housing-project)

`Python` · `scikit-learn` · `Streamlit` · `Git LFS`

- Rental-price prediction over **270,000+** listings, deployed with city comparison and a deal evaluator
- A 285 MB dataset handled with Git LFS; preprocessing → modelling → deployment end to end
- Deployed on Streamlit Community Cloud — the free tier sleeps when idle, so the app may need a moment to wake

<br>

## How I work — the enzyme pipeline, end to end

Real numbers from [`enzyme-variant-browser`](https://github.com/jahnnobit/enzyme-variant-browser).
Every stage either keeps a row or says why it dropped it.

```mermaid
flowchart LR
    A["UniProt snapshot<br/>10,931 enzymes"] --> B["48,931 single<br/>substitutions"]
    B --> C{"18 ordered<br/>labelling rules"}
    C -->|"26,796 unclear"| X["Dropped,<br/>not guessed"]
    C --> D["22,135 labelled<br/>73.4% damaging"]
    D --> E["Biochemical features<br/>BLOSUM62 · charge · active site"]
    E --> F["Biochemistry rules<br/>0.663"]
    E --> G["Gradient boosting<br/>grouped by protein · 0.718"]
    F --> H{"Beats the<br/>rules?"}
    G --> H
    H -->|"+0.055"| I["External test<br/>450 unseen enzymes"]
    I --> J["0.688 vs 0.638<br/>the honest number"]

    style X fill:#30363d,stroke:#8b949e,color:#c9d1d9
    style J fill:#1b4332,stroke:#2dd4a7,color:#d8f3dc
```

<br>

## Open to

Graduate and junior roles in **data science, machine learning or clinical data** —
Germany, Europe, or remote. Available immediately.

| | |
|---|---|
| 📍 | Nürnberg, Germany |
| 🎓 | M.Sc. Data Science, Digital Health (1.7) · B.Sc. Biochemistry, Biotechnology & Genetics |
| 🗣️ | English C1 · German B1, working towards B2 · Bengali (native) · Hindi |
| 📫 | **jahnnobit@gmail.com** |

<div align="center">
<br>
<sub>Numbers on this page come from runs you can repeat: every repository builds its own results table.</sub>
</div>
