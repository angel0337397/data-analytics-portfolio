# Data Analytics Portfolio
### Zixuan (Angel) Li · Emory University, Goizueta Business School

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/li-zixuan/)
[![Email](https://img.shields.io/badge/Email-D44638?style=flat&logo=gmail&logoColor=white)](mailto:Zixuan.li@emory.edu)
[![Portfolio](https://img.shields.io/badge/Portfolio-1B3A6B?style=flat&logo=google-chrome&logoColor=white)](https://angel0337397.github.io/index1.html)

I am a BBA student at Emory University concentrating in Finance and Information Systems & Operations Management, with a minor in Data Science. My interests include applied statistics, machine learning, healthcare data science, and experimental research.

## Research experience

### Oncology accelerated approval — DahShu IDSWG (Aug 2026–present)
Research collaborator studying clinical evidence and trial design associated with FDA accelerated approval of oncology therapies. My work includes structured dataset construction, evidence validation, descriptive analysis, and nested multivariable logistic regression. Ongoing work explores post-approval outcomes using Cox proportional hazards models.

### [Stroke outcomes and physiological rhythms — Emory Center for Data Science (Sep 2026–present)](./06_stroke-physiological-rhythm-analysis/)
Research assistant developing and benchmarking signal-processing and periodic-regression pipelines on controlled synthetic heart-rate, activity, and sleep time series before wearable data collection. Methods include FFT, continuous and discrete wavelet transforms, and multi-component cosinor regression for estimating physiological rhythm parameters.

The stroke project includes three synthetic-data demonstration notebooks, including a logistic regression benchmark comparing cosinor, Fourier, wavelet and combined features on simulated outcomes. No real patient data or unpublished clinical results are included. The oncology project is a research summary only.

## Additional selected projects

### [Hospital Readmission Prediction (Spring 2026)](./07_hospital-readmission-prediction/)
Two-person course project analyzing 101,766 diabetic inpatient encounters across 130 US hospitals. Engineered clinical features and benchmarked seven predictive models; tuned XGBoost achieved a test AUC of 0.665. Explored class imbalance through threshold adjustment and autoencoder-based anomaly detection.

### [FairLens: Consumer Complaint NLP & Prioritization (Spring 2026)](./08_fairlens-complaint-prioritization/)
Group project comparing structured features, TF-IDF/PCA, and sentence embeddings on 10,000 consumer complaints. Used XGBoost, SHAP, and cost-sensitive threshold optimization to connect classification decisions with simulated operational value.

**Award:** VisionX received first place in Execution and Craftsmanship at the Spring 2026 Think.Code.Make showcase.

Both projects include analysis source files and methodological summaries. The FairLens notebook requires authorized access to the instructor-provided library and dataset.

---

## 📂 Projects

### [01 · Tipping Behavior — Regression Analysis](./01_tipping-behavior/)
> *Statistical Analysis · Python · OLS Regression · Hypothesis Testing*

End-to-end analysis of 244 restaurant tables across 7 days. Built three OLS regression models to identify the true drivers of tip amounts — controlling for total bill, party size, day, and shift. Includes t-tests, Cohen's d effect sizes, correlation analysis, and an executive summary deck for non-technical stakeholders.

**Key finding:** Bill size is the primary driver of tip amount. Guests tip at roughly the same *rate* regardless of time, day, or demographics — what changes the absolute tip is how much they spend.

`Python` `Statsmodels OLS` `Seaborn` `Pandas` `Hypothesis Testing` `SciPy`

---

### [02 · Eastville Real Estate Analysis](./02_real-estate-analysis/)
> *Exploratory Data Analysis · Python · Correlation · Effect Size*

Comprehensive EDA of 108 Eastville homes examining what drives residential property prices. Combines single-variable analysis, two-variable comparisons, statistical significance testing, and practical effect size measurement (Cohen's d).

**Key finding:** Square footage is the strongest price driver (r = 0.772). Ranch-style homes command a significant premium over Cape Cod and Two-story homes; the Cape Cod vs. Two-story price difference is not statistically significant (p = 0.65).

`Python` `SciPy` `Seaborn` `Matplotlib` `Correlation Analysis` `Cohen's d` `Feature Engineering`

---

### [03 · Hotel Revenue Sales Driver Analysis](./03_hotel-sales-driver/)
> *Data Analysis · Python · Revenue Analytics*

Python analysis identifying and quantifying key drivers of hotel sales revenue. Explores the relationships between occupancy rates, pricing strategy, seasonality, and booking channels to surface actionable revenue optimization insights.

`Python` `Pandas` `Matplotlib` `Revenue Analytics` `Data Visualization`

---

### [04 · AI Bidding Optimization — Emory AI & Data Lab](./04_ai-bidding-optimization/)
> *Machine Learning · Python · Research Collaboration*

Collaborated with Techbridge to develop machine learning models optimizing bidding behavior in a real-world procurement context. End-to-end pipeline: data ingestion, cleaning, feature engineering, model training and validation. Full codebase maintained in the lab's collaborative repository.

**[→ View full repo: Group-22-AI.Data-Lab](https://github.com/catherine-n/Group-22-AI.Data-Lab)**

`Python` `Machine Learning` `Feature Engineering` `Data Cleaning` `GitHub`

---

### [05 · Causal Alignment Prompting (CAP) — LLM Synthetic Survey Augmentation](./05_CAP-llm-augmentation/)
> *Causal Inference · R · RCT Design · LLM Augmentation · Hypothesis Testing*

Tested whether large language models can act as synthetic survey respondents to augment a small policy-framing RCT without distorting causal estimates. Our team evaluated **Causal Alignment Prompting (CAP)** using a pre-specified validation framework on a two-arm gain vs. loss experiment (N = 253). The augmentation failed equivalence criteria, demonstrating why structured validation protocols matter before using AI-generated data for inference.

**[→ View project: 05_CAP-llm-augmentation](./05_CAP-llm-augmentation/)**

`R` `Quarto` `LLM Augmentation` `RCT Design` `Causal Inference` `Hypothesis Testing` `Experimental Methods`

## Technical skills

- **Programming:** Python, R, SQL, Quarto, Git/GitHub
- **Statistical methods:** OLS and logistic regression, experimental design, causal inference, bootstrap estimation, equivalence testing, survival analysis
- **Machine learning:** scikit-learn, XGBoost, SHAP, NLP embeddings, autoencoder anomaly detection, cost-sensitive classification
- **Time series:** FFT, wavelet transforms (PyWavelets), cosinor regression (CosinorPy)
- **Data tools:** pandas, NumPy, Statsmodels, Excel, Tableau

## Education and teaching

**Emory University, Goizueta Business School** — Atlanta, GA  
BBA | Finance and Information Systems & Operations Management | Minor: Data Science  
Expected May 2027 | GPA: 3.95 / 4.00  
Dean's List: Spring 2024, Fall 2025, Spring 2026  
Teaching Assistant: QTM 100 (Statistical Inference) and ISOM 351 (Process & Systems Management)

**Languages:** Mandarin Chinese (native), English (fluent), Korean (intermediate)

*Last updated: December 2026*
