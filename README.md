# 📘 **Portuguese Bank Marketing Campaign Optimization – End-to-End Data Science Project**

*A Statistical, Predictive & BI Solution for Outbound Banking Campaigns*

---

# ⭐ **Executive Summary**

This project analyzes **45,211 customer records** from a Portuguese bank’s marketing campaigns to understand why customers subscribe to term deposits — and how the bank can significantly improve campaign ROI.

### 🔥 TL;DR (30-Second Summary)

**Prioritize high-balance, tertiary-educated customers contacted via cellular channels.
Use the XGBoost lead-scoring model to call the most likely customers first. In the test data, the top 10% of scored customers subscribed at 49%, against 12% overall.**

### 🧩 Key Findings

* **Customers contacted by cellular phone subscribe slightly more often** than by telephone (14.9% against 13.4%, p=0.015).
* **Higher account balance strongly predicts subscription** (~35% difference).
* **Education influences conversion** — tertiary customers are most receptive.
* **Retired & unemployed groups engage longest**, on average.
* **Leak-free XGBoost model** finds a top 10% group that subscribes about 4.2× as often as the average customer in the test data.

### 🛠 Deliverables

* ✔ Statistical testing (two-group comparison, Chi-Square, t-Test, ANOVA)
* ✔ Predictive modeling pipeline
* ✔ Champion model (XGBoost, no leakage)
* ✔ FastAPI service (runs locally)
* ✔ Power BI storytelling dashboard
* ✔ Example impact calculation

---

# 🧩 **Business Problem**

The bank invests heavily in outbound calling campaigns, but conversion rates remain **~12%**.
The bank struggles with:

* Inefficient targeting
* No prioritization of high-likelihood customers
* High agent workload with low ROI
* Lack of insight into influential customer characteristics
* No deployable predictive system

---

# 🎯 **Business Requirements**

The project must deliver:

1. **Drivers of subscription** (demographics, financial behavior, past engagement).
2. **Optimal channel strategy** (telephone vs cellular).
3. **Lead scoring to prioritize customers** before calling.
4. **Statistically validated recommendations** (confidence intervals, uplift).
5. **Actionable business insights** for non-technical stakeholders.
6. **Prediction API** (FastAPI).
7. **Integration-ready outputs** for Power BI, CRM tools, and marketing teams.
8. **Data governance alignment** (fairness, privacy, compliance).

---

# 📁 **Repository Structure (Actual File System)**

This project is organized using a **production-style structure**:

```
📁 Marketing-Campaign-Optimization
│
├── artifacts/
├── Dataset/
├── Images/
├── model/
│   └── champion_pipeline.joblib      ← Final selected model
│
├── Notebook/
│   ├── 01_Bank_Marketing_Data_Understanding_and_Setup.ipynb
│   ├── 02_Bank_Marketing_Statistical_Tests.ipynb
│   └── 03_Bank_Marketing_Predictive_modeling.ipynb
│
├── Report/
│
├── src/
│   ├── api.py
│   └── run_api_setup_commands.txt
│
├── Visualisation/
│   ├── Bank Marketting campaing visualisation.pbix
│
└── README.md
```
---

# 📂 **Phase 1 — Data Understanding & Profiling**

### Key insights:

* **duration** removed due to data leakage.
* **balance** heavily right-skewed → `balance_log` created.
* **pdays, poutcome, previous** highly correlated → engineered into `was_contacted_before`.
* Categorical features encoded properly for modeling.

---

# 🧪 **Phase 2 — Statistical Testing (Business-Driven)**

### 1. **Two-Group Comparison — Contact Type**

**Cellular = 14.9%**, **Telephone = 13.4%**
Difference = +1.5 percentage points, p-value = 0.015

**Conclusion:** Cellular customers subscribe slightly more often. This is existing data and not a controlled A/B test, so it shows a link and not a cause.

---

### 2. **Chi-Square — Education**

p ≈ 1.63e-51 → Education strongly influences subscription.

**Tertiary > Secondary > Primary**

---

### 3. **t-Test — Balance Difference**

Subscribers maintain **~35% higher balances** (p < 0.001).

**High financial capacity = higher conversion likelihood.**

---

### 4. **ANOVA — Job Type & Call Duration**

Retired & unemployed groups → longest engagement.

**Guidance:**

* Longer scripts for engaged segments
* Short scripts for busy segments (technicians, students)

---

# 🤖 **Phase 3 — Predictive Modeling**

### Models:

* Logistic Regression (baseline)
* Random Forest (without leakage)
* **XGBoost (Champion)**

### 🏆 **Champion Model: XGBoost (No Duration)**

| Metric   | Validation | Test  |
| -------- | ---------- | ----- |
| AUC      | 0.807      | 0.805 |
| Accuracy | ~83%       | ~83%  |

Only about 12% of customers subscribe, so accuracy alone is misleading. AUC is the main measure.

### Top Predictors:

* Previous campaign success
* Balance_log
* Contact type
* Education
* Housing loan

---

# 📊 **Phase 4 — Power BI Dashboard**

### Page 1 — Campaign Overview

Customer profiles, reach, conversions, seasonality.

### Page 2 — Key Drivers

All statistical test insights visualized.

### Page 3 — Predictive Insights

* Probability distribution
* Segment opportunity matrix
* Key driver charts
* Recommendations panel

---

# 💰 **Phase 5 — Example Impact (For 10,000 Contacts)**

These figures are an illustration. The conversion rates and the €150 value per customer are assumptions, not measured results.

| Scenario        | Conv Rate | Incremental Conversions | Revenue @ €150 each |
| --------------- | --------- | ----------------------- | ------------------- |
| Baseline        | 12%       | –                       | –                   |
| Model Targeting | 15%       | +300                    | €45,000             |
| Cellular-First  | 14%       | +200                    | €30,000             |

The two scenarios overlap, so their values must not be added together.

---

# 🚀 **FastAPI Service**

### Endpoints Overview

| Endpoint                  | Method | Description                                       |
| ------------------------- | ------ | ------------------------------------------------- |
| `/predict`                | POST   | Score a single customer (JSON → probability)      |
| `/predict_batch`          | POST   | Upload CSV, return filename in predictions folder |
| `/predictions/{filename}` | GET    | Download prediction CSV                           |

### Notes:

* `/predict` uses **Pydantic** for strict validation.
* CORS wide open for dev → restrict in production.
* Add **API authentication** (OAuth2/API keys) before deployment.
* Designed for seamless integration with Power BI or CRM.

---

# ⚙️ **Setup & Run Instructions (FastAPI)**

```bash
# 1. Create virtual environment
python -m venv .venv

# 2. Activate (PowerShell)
.venv\Scripts\activate.bat

# 3. Install dependencies
pip install -r artifacts/requirements_clean.txt
# or use full:
pip install -r artifacts/requirements_orginal_backup.txt

# 4. Upgrade pip
python -m pip install --upgrade pip

# 5. Verify installation
python - <<'PY'
import fastapi, uvicorn, pandas, sklearn, joblib, streamlit, xgboost
print("Imports OK")
PY

# 6. Run FastAPI app
uvicorn src.api:app --reload --host 0.0.0.0 --port 8000
```

Open the API docs:
👉 [http://localhost:8000/docs](http://localhost:8000/docs)

---

# 🛡 **Before Real Use**

* The model uses age, marital status and education. Check it for unfair treatment of customer groups first.
* Confirm customer consent and data protection rules with a legal team.
* Check the model every quarter for **model drift**.

---

# 🔄 **Reproducibility**

* Pinned dependency files
* `champion_pipeline.joblib` saved
* Constant seeds for reproducibility
* Sequential Jupyter workflow
* Metadata + comparison results included
* API tested via sample payloads