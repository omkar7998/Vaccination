# Vaccine & Disease Analysis Project

## Project Overview
This project analyzes global vaccination and disease datasets to explore the impact of vaccines, identify coverage gaps, evaluate vaccination campaigns, and support public health decision-making.

**Objective:**  
- Assess disease trends before and after vaccination campaigns.  
- Quantify vaccine coverage and identify low-coverage regions.  
- Estimate vaccine demand for high-risk populations.  
- Compare vaccination strategies and detect disparities.  

**Datasets Used:**  
1. `cases_df` – Disease cases per country and year.  
2. `coverage_df` – Vaccine coverage and target population.  
3. `intro_df` – Vaccine introduction year per country.  
4. `schedule_df` – Vaccination schedules and target populations.  
5. `incidence_df` – Disease incidence rates.  

**Tools & Libraries:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook/VS Code.

---

## Project Structure

### Easy Level Analysis (Q1–Q10)
1. Q1: Correlation between vaccine introduction and disease reduction.  
2. Q2: Trend in disease cases before and after vaccination.  
3. Q3: Diseases with most significant reduction due to vaccination.  
4. Q4: Percentage of target population covered by each vaccine.  
5. Q5: Impact of vaccination schedule on coverage.  
6. Q6: Disparities in vaccine introduction across WHO regions.  
7. Q7: Correlation between coverage and disease reduction.  
8. Q8: Regions with low coverage despite high vaccine availability.  
9. Q9: Coverage gaps for high-priority vaccines.  
10. Q10: Disease prevalence by geographic area.  

### Scenario-Based Analysis (S1–S10)
1. S1: Identify regions with low vaccination coverage.  
2. S2: Evaluate measles vaccination campaign effectiveness.  
3. S3: Estimate vaccine demand for upcoming year.  
4. S4: Outbreak response planning (e.g., influenza).  
5. S5: Track global progress toward 95% measles coverage.  
6. S6: Allocate vaccines to high-risk populations.  
7. S7: Detect disparities in coverage across age groups.  
8. S8: Determine seasonal variations in vaccination rates.  
9. S9: Identify coverage gaps for high-priority diseases.  
10. S10: Compare effectiveness of different vaccination strategies.  

---

## Key Visualizations
- Line charts showing disease trends before and after vaccination introduction.  
- Bar charts summarizing vaccine demand and coverage for high-risk populations.  
- Comparative coverage plots across regions or strategies.  
- Summary tables for coverage percentages, gaps, and high-risk populations.  

---

## Challenges & Solutions
- **Messy/Inconsistent Data:** Standardized column names and applied robust filtering.  
- **Empty/NaN Values:** Graceful handling to avoid crashes and misleading results.  
- **Complex Age Codes:** Considered all non-null `targetpop` as high-risk for analysis.  
- **Missing Strategy Columns:** Used proxy columns or assumptions for comparative analysis.  

---

## Conclusion
This project successfully analyzed global vaccination and disease datasets to:  
- Quantify vaccine impact and coverage disparities.  
- Evaluate campaign effectiveness and estimate vaccine demand.  
- Guide public health decision-making and resource allocation.  

**Future Improvements:**  
- Integrate socio-economic and demographic data.  
- Automate detection of vaccination strategies.  
- Develop an interactive dashboard for real-time exploration of datasets.  

---

