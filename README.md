# Student Budget Literacy & Fiscal Comprehension Audit (N = 40)

An empirical field study and quantitative data audit evaluating awareness versus actual conceptual understanding of Union Budget and macroeconomic terminology among undergraduate students at **Bharat College of Arts & Commerce (University of Mumbai)**.

---

## 1. Individual Contribution & Team Context

* **Project Lead & Primary Data Analyst:** **Dhruv Chhaganlal Shah** (4-Member S.Y.B.Com Economics Field Study Team: Dhruv C. Shah, Rani Singh, Sneha Verma, Raj Zanje; Mentored by Prof. Farida Khopoliwala).
* **My Specific Contributions:**
  * Designed the structured mixed-methods questionnaire and diagnostic 10 point budget comprehension rubric.
  * Conducted direct in-person interviews and group discussions across the 40 student stratified cohort.
  * Built the raw-to-cleaned data standardization pipeline (`student_budget_survey_raw_40.csv` -> cleaned output), Excel PivotTables & Executive Dashboard (`student_budget_literacy_workbook.xlsx`), SQL queries (`budget_literacy_queries.sql`), and Python statistical significance scripts (`budget_literacy_analysis.py`).
  * Authored the primary analytical report and presented curriculum recommendations to college faculty.

---

## 2. Key Quantitative Findings & Visual Summary

### Stream-Wise Performance (Appendix B)

| Academic Stream | Sample Size (`n`) | Term Awareness (%) | Conceptual Accuracy (%) | Avg. Quiz Score (`/10`) | Primary Information Channel |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Commerce (`B.Com`)** | 20 | **90.0%** (18/20) | **45.0%** (9/20) | **6.45 ± 2.26** | Curriculum Textbooks (55%) & Financial News (20%) |
| **Computer Science (`B.Sc CS`)** | 20 | **45.0%** (9/20) | **5.0%** (1/20) | **3.15 ± 1.84** | Social Media Reels (65%) & Family Discussions (30%) |
| **Total / Overall** | **40** | **67.5%** (27/40) | **25.0%** (10/40) | **4.80 ± 2.63** | Mixed Formal & Informal Channels |

<img src="budget_literacy_stream_comparison.png" alt="Student Budget Literacy Stream Comparison" width="750" />

### Overall Comprehension Distribution (Appendix A)

| Comprehension Category | Student Count (`n = 40`) | Share of Cohort (%) | Analytical Observation |
| :--- | :---: | :---: | :--- |
| **Correct Understanding** | 10 | **25.0%** | Accurately defined fiscal deficit, tax slabs, and capital vs. revenue outlays |
| **Partial Understanding / Confused** | 17 | **42.5%** | Recognized buzzwords from social media/news but confused technical definitions |
| **No Knowledge** | 13 | **32.5%** | Unable to interpret basic Union Budget terminology; predominantly non-commerce |

### Hypothesis Testing, p-Values & Effect Sizes

To verify that observed differences between Commerce and Computer Science students are not due to random chance (`N = 40`), two tailed significance tests and standardized effect sizes were computed:

| Metric Compared | Commerce (`n=20`) | Computer Science (`n=20`) | Statistical Test | Test Statistic | p-Value | Effect Size | Interpretation |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| **Term Awareness Rate** | 90.0% (18/20) | 45.0% (9/20) | Chi-Square (df=1) | 9.23 | **0.0024** | **Cramer's V = 0.48** (2.0x Risk Ratio) | Statistically Significant (Large Effect) |
| **Conceptual Accuracy** | 45.0% (9/20) | 5.0% (1/20) | Chi-Square (df=1) | 8.53 | **0.0035** | **Cramer's V = 0.46** (9.0x Risk Ratio) | Statistically Significant (Large Effect) |
| **Diagnostic Quiz Score** | 6.45 / 10 | 3.15 / 10 | Welch's Two-Sample t-Test | 5.06 | **< 0.0001** | **Cohen's d = 1.60** | Highly Significant (Very Large Effect) |

---

## 3. Data-Cleaning Pipeline (`Raw -> Cleaned`)

Field questionnaires contained inconsistent casing, abbreviated stream labels (`"B.Com (Commerce)"`, `"B.Sc. CS"`), and shorthand flags (`"Y"`, `"yes"`, `"Partially Understood / Confused"`). The ETL function `clean_raw_survey()` in `budget_literacy_analysis.py` transforms `student_budget_survey_raw_40.csv` into the standardized dataset used across the workbook and charts:

1. **ID Standardization:** Normalizes respondent IDs (`"s01"` -> `"S01"`).
2. **Stream & Cohort Canonicalization:** Maps raw string variants (`"B.Com (Commerce)"`, `"commerce"`) to `"Commerce"` and `"Computer Science"`.
3. **Boolean & Category Mapping:** Standardizes `"Y"` / `"yes"` to `"Yes"`, and maps free-text rubric notes into the 3 canonical comprehension tiers (`"Correct"`, `"Partial/Confused"`, `"No Knowledge"`).
4. **Type Enforcement:** Validates `quiz_score_out_of_10` as bounded integers (`0–10`) with zero missing values.

---

## 4. Methodology & Limitations

* **Sampling Design:** Stratified equal-allocation sample of **N = 40 undergraduate students** (**20 Commerce** and **20 Computer Science**) at Bharat College of Arts & Commerce, Badlapur, maintaining gender balance (20 Female, 20 Male).
* **Instruments:** Closed-ended term recognition survey paired with open-ended diagnostic interviews testing definitions of *Fiscal Deficit*, *Revenue vs. Capital Expenditure*, *Direct vs. Indirect Taxes*, and *Income Tax Slabs*.
* **Limitations:** Single institution cross-sectional snapshot (`N = 40`); while sufficient to detect large between-stream effects (`p < 0.01`), finer sub-group splits require a larger multi-college sample.

---

## 5. Actionable Recommendations

1. **Cross Disciplinary Financial Literacy Modules:** Introduce a mandatory 2-credit practical budgeting and taxation module for non-commerce (`B.Sc CS` / STEM) undergraduates under the NEP framework to close the 9x conceptual accuracy gap.
2. **Annual Interactive "Mock Budget" Workshops:** Replace passive textbook definitions with pre-Budget college quizzes and live Union Budget decoding sessions—targeting the **42.5% "Partial/Confused" cohort** who already have interest but struggle with fiscal jargon.
3. **Verified Short-Form Digital Explainers:** Because **65% of Computer Science students** rely on social media for financial news, college clubs should curate verified 60-second infographics and RBI/Ministry of Finance explainers.

---

## 6. Repository Files

* `student_budget_literacy_workbook.xlsx` — Multi sheet Excel workbook containing the Executive Dashboard & Pivot Summary, Cleaned Survey Data, and Raw Field Responses.
* `student_budget_survey_raw_40.csv` — Unstandardized raw field survey log (input to the ETL cleaning pipeline).
* `budget_literacy_analysis.py` — End-to-end Python script executing the ETL pipeline, Chi-Square & Welch's t-test calculations, and chart generation.
* `budget_literacy_queries.sql` — Relational SQL script reproducing all stream and channel aggregations.
* `budget_literacy_stream_comparison.png` — High-resolution chart comparing Term Awareness vs. Conceptual Accuracy by stream.
