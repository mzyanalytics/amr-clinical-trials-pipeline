# amr-clinical-trials-pipeline
# AMR Clinical Trials Pipeline & Sponsor Scale Analysis

An automated Python data pipeline querying the **ClinicalTrials.gov v2 REST API** to analyze the global Antimicrobial Resistance (AMR) therapeutic pipeline across both clinical stages (**Bio-Data**) and sponsor funding scale (**Bio-Fintech**).

![AMR Clinical Pipeline Analysis](amr_clinical_pipeline_analysis.png)

## Key Takeaways
* **Pipeline Distribution (Bio-Data):** Analyzed **[Total Trials from Cell 4]** registered AMR trials across interventional phases, highlighting early-to-late clinical development bottlenecks.
* **Sponsor & Capital Scale (Bio-Fintech):** Industry sponsors (`Pharma / Biotech Industry`) showed a median enrollment of **[Industry Median]** patients with a **[Industry %]%** completion rate, compared to **[Academic Median]** median enrollment and **[Academic %]%** completion across `University / Hospital` studies.
* **Tech Stack:** Python, `requests` (REST API extraction), `pandas` (JSON flattening & data cleaning), and `seaborn` / `matplotlib` (multi-panel statistical visualization).
