# Hospital Bed-Turnover & Patient Experience Simulation

## Overview
A stochastic Discrete Event Simulation (DES) built in Python to model inpatient flow, ward bottlenecks, and clinician discharge workflows across a multi-ward hospital system. Designed to evaluate operational interventions that reduce patient wait times and mitigate prolonged boarding delays without disrupting clinical staff schedules.

## System Architecture & Modeling Methodology
* **Simulation Engine:** Developed in Python using **SimPy**, **NumPy**, and **SciPy**.
* **Stochastic Arrival & Service Processes:**
  * Modeled time-varying inpatient demand via non-homogeneous Poisson arrival processes.
  * Parameterized specialty-specific length-of-stay and treatment distributions across multiple hospital wards.
  * Incorporated clinician discharge approval windows and environmental services (EVS) bed-cleaning turnover handoffs.
* **Experimental Design & Variance Reduction:**
  * Executed a **12-scenario Common Random Numbers (CRN)** experiment across 24-hour discharge approval windows to isolate policy effects from stochastic noise.
  * Evaluated statistical significance using **Bonferroni-corrected paired-$t$ confidence intervals** ($\alpha = 0.0045$).

## Key Findings & Operational Recommendations
* **Cross-Ward Bed-Sharing Intervention:**
  * Relieved severe ward-specific capacity bottlenecks, reducing target ward wait times by **86%**.
  * Decreased the proportion of ward patients experiencing prolonged **5+ hour delays by 22.3%**.
  * Lowered overall system-wide inpatient wait times by **0.62 hours**.
* **Discharge Approval Window Optimization:**
  * Shifting physician discharge approval windows (e.g., to 13:00–15:00) yielded no statistically significant improvement over the baseline 15:00–17:00 schedule at the $\alpha = 0.0045$ threshold.
  * **Recommendation:** Retain existing physician discharge schedules to avoid unnecessary clinical workflow disruption while prioritizing cross-ward bed-sharing policies.

## Tech Stack
* **Language:** Python 3
* **Libraries:** `simpy`, `numpy`, `scipy`
