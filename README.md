# 📊 End-to-End A/B Testing & Revenue Impact Analysis: New Landing Page

## 📌 Business Problem & Overview
An e-commerce platform launched a new landing page design to improve conversion rates. The core objective of this project is to evaluate whether the new landing page (**Treatment**) drives a statistically significant uplift in conversion rates and monetization metrics compared to the original design (**Control**).

Rather than evaluating conversion rates in isolation, this analysis employs a dual-hypothesis testing framework to measure long-term stability and financial impact (ARPU & AOV) across various user segments.

---

## 🛠️ Methodology & Tech Stack
* **Language & Tools:** Python, Jupyter Notebook, VS Code
* **Libraries:** `pandas`, `numpy`, `statsmodels`, `scipy.stats`, `matplotlib`, `seaborn`
* **Statistical Framework:**
  * **Two-Sample Z-Test for Proportions:** Evaluating overall & segmented Conversion Rate (CR) differences.
  * **Welch’s Two-Sample T-Test:** Assessing Average Revenue Per User (ARPU) differences without assuming equal variances.
  * **Temporal Dynamics Analysis:** Checking daily trends to detect potential *Novelty Effects* or *Primacy Effects*.

---

## 🔬 Analysis Pipeline & Key Findings

### Phase 1 & 2: Data Hygiene & Integrity Validation
* Validated dataset schema and removed mismatched records (e.g., treatment users assigned to old pages).
* Deduplicated user records to ensure single-exposure evaluation per `user_id`.

### Phase 3 & 4: Hypothesis Testing & Novelty Effect Check
* **Primary Conversion Rate:** The Treatment group demonstrated a statistically significant increase in conversion rate compared to the Control group ($p$-value $< 0.05$).
* **Temporal Stability:** Analysis of the daily conversion rate trend over the testing period showed consistent outperformance by the Treatment group without decay, confirming the absence of a *Novelty Effect*.

<img width="989" height="390" alt="image" src="https://github.com/user-attachments/assets/15044607-2f68-4d13-8915-c7bea393c6b2" />

*Figure 1: Daily Conversion Rate Trend showing stable long-term performance gap between Treatment and Control.*

### Phase 5: Subgroup Deep-Dive & Financial Uplift Analysis
* **Device Segmentation:** Segmented Z-tests confirmed that the conversion uplift is consistent across all device types, with no underperforming subgroup.
* **Behavioral Drivers:** Converted users exhibited higher average session durations and page views compared to non-converted users.
* **Revenue Impact (ARPU & AOV):** Welch's T-Test on revenue metrics confirmed a statistically significant uplift in Average Revenue Per User (ARPU), proving that the new landing page drives tangible financial value.

<img width="790" height="440" alt="image" src="https://github.com/user-attachments/assets/289819b1-e1de-4ba6-b283-140aad2c9c75" />
<img width="1190" height="440" alt="image" src="https://github.com/user-attachments/assets/af0c5ae4-9bbf-4257-aaf8-45ca153edb9b" />


*Figure 2: Subgroup Conversion Rate by Device Type and Revenue Impact (ARPU & AOV) Comparison.*

---

## 💡 Strategic Business Recommendations

1. **Full Rollout Recommended:** Deploy the new landing page to 100% of incoming traffic based on the statistically significant uplift in both conversion rate and ARPU.
2. **Infrastructure Readiness:** Monitor server bandwidth and checkout gateways to handle increased concurrent transaction volumes.
3. **Iterative Optimization:** Use behavioral insights (session duration and page depth) to optimize high-converting entry points further.

---

## 📁 Repository Structure
```text
├── data/
│   └── AB_Testing_Data.csv      # Raw and cleaned dataset
├── notebook/
│   └── AB_Testing_Analysis.ipynb # Complete analysis & visualizations
└── README.md                    # Executive project documentation
```
## 📖  Interactive Notebook
Explore the full analysis and dataset on [Kaggle Notebook](https://www.kaggle.com/code/jihandewana/a-b-testing-revenue-impact-analysis).
