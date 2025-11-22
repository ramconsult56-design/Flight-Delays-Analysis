# ✈️ Airpath Project: Flight Delay Risk Mitigation

## Executive Summary

The "Airpath" project addresses a significant vulnerability within the US air travel system: the cascading effect of late aircraft, particularly during peak operating hours. Using 2024 Bureau of Transportation Statistics (BTS) flight data, this analysis first established that **Late Aircraft Delay (LAD)** is the primary driver of major delays for most carriers.

The core vulnerability was identified as the **Evening Delay Cascade**, where delay severity and the probability of a $\ge 15$-minute delay increase sharply after 7:00 PM, peaking around 8:00 PM due to accumulated aircraft lateness across critical hubs like Dallas/Fort Worth, Chicago, and Charlotte.

To move from reactive scheduling to proactive risk mitigation, a classification model was developed using **XGBoost** to predict the probability of a *Significant Delay* ($\ge 45$ minutes). This predictive capability forms the foundation of a proposed **Risk-Optimized Multi-Leg Route Planner**, which can select resilient flight itineraries by penalizing routes with high delay risk.

***

## 1. Project Objective and Scope

**Objective:**
To analyze US domestic flight operations data and develop a predictive framework capable of identifying and mitigating the risk of significant flight delays across the national air network.

**Key Question:**
Can flight data be used to accurately forecast the risk of a significant delay ($\ge 45$ minutes) on a per-flight basis, and can this risk score be leveraged to optimize complex travel itineraries?

**Dataset:**
Bureau of Transportation Statistics (BTS) Flight Delay Master Dataset (2024)

## 2. Data Engineering (ETL)

The initial process focused on creating a clean, high-quality master file suitable for large-scale analysis and machine learning.

| Step | Action | Output |
| :--- | :--- | :--- |
| **Ingestion** | Loaded 12 monthly ZIP files containing raw CSV data. | Full master DataFrame (7,079,061 records). |
| **Cleaning** | Applied standard filtering: removed all **cancelled** flights to ensure the model focuses only on completed legs with valid arrival data. | ts_flight_delay_master_2024.parquet.gzip (6,982,746 samples). |
| **Feature Prep** | Dropped over 70 irrelevant, redundant, or data-leakage prone columns (e.g., actual elapsed time, individual diversion airport details). | Cleaned DataFrame ready for EDA/ML. |
| **Storage** | Saved the cleaned, concatenated data to a **Parquet (.gzip)** file for efficient, type-preserved storage and fast loading. | Optimized persistent storage. |

## 3. Exploratory Data Analysis (EDA)

The EDA focused on dissecting the causes and timing of delays to inform feature selection for the predictive model.

### Key Analytical Findings

| Finding | Details | Significance |
| :--- | :--- | :--- |
| **Cause Dominance** | For the majority of major US carriers (including Southwest, American, and United), **Late Aircraft Delay (LAD)** is the most frequent primary cause of significant incidents ($\ge 15$ mins). | Confirms that delays are often *propagated* from prior flights, indicating scheduling fragility rather than isolated failure. |
| **Evening Cascade** | The **Average Arrival Delay** and the **Probability of a $\ge 15$-minute delay** show a dramatic, non-linear increase after 6:00 PM, peaking severely between 8:00 PM and 9:00 PM. | This time-based cascade proves that operational buffers are being exhausted throughout the day, creating high risk for evening travel. |
| **Geographic Hotspots** | Key hubs, notably **Dallas/Fort Worth (DFW), Chicago (ORD),** and **Charlotte (CLT)**, are disproportionately responsible for originating Late Aircraft Delay incidents. | These cities represent critical points of failure where network stress is most likely to be amplified. |

## 4. Machine Learning Implementation

The project objective was met by implementing a high-performance classification model to quantify delay risk.

**Modeling Objective:** Binary classification to predict if a flight will incur a **Significant Delay** (target variable  = \text{Arrival Delay} \ge 45 \text{ minutes}$).

### 4.1 Feature Engineering

The 712 final features were engineered to capture temporal, spatial, and logistical factors known to influence flight propagation:

* **Temporal:** Month, DayOfWeek, and DepTimeBlk (ordinally encoded to preserve the time-order relationship).
* **Logistical:** DistanceGroup (ordinal).
* **Categorical:** Extensive **One-Hot Encoding** of high-cardinality features: Reporting_Airline, Origin, and Dest.

### 4.2 Model Training and Performance

Given the severe class imbalance (only $\mathbf{9.72\%}$ of the final sample set had a significant delay), a robust gradient-boosting framework was selected.

* **Model:** **XGBoost Classifier**.
* **Imbalance Handling:** The model was explicitly tuned using the scale_pos_weight parameter (calculated value: **.29$**) to prioritize the correct identification of the minority class (delays).
* **Evaluation Metric:** **ROC AUC Score**, as accuracy is misleading in highly imbalanced problems.

| Metric | Result | Interpretation |
| :--- | :--- | :--- |
| **ROC AUC Score** | $\mathbf{0.7142}$ | The model has a good ability to distinguish between high-risk and low-risk flights, performing significantly better than random chance (.5$). |
| **Recall (Delay Class)** | $\mathbf{0.66}$ | When a flight was predicted to be delayed, the model correctly captured 66% of the actual delays (critical for a risk mitigation application). |
| **Precision (Delay Class)** | $\mathbf{0.17}$ | The low precision indicates high false-positive rate, which is acceptable in a planning tool, as it prioritizes warning users of potential risk over minimizing false alarms. |

## 5. Risk-Optimized Route Planning

The practical value of the predictive model is realized through a conceptual routing framework that minimizes total travel cost defined by both time and risk.

**Proposed System:** **Risk-Optimized Multi-Leg Route Finder**

* **Data Integration:** The XGBoost model's output probability (Risk Score: $\mathbf{P}(\text{Delay} \ge 45 \text{ mins})$) is assigned as a weight to every potential flight leg.
* **Cost Function ($):** A customized shortest-path algorithm (conceptually, a modified Dijkstra's or A\*) is used to search the flight network. The edge cost $ for a single flight leg is defined as:
    ---C = \text{Scheduled Time} + (\alpha \times \text{Risk Score} \times 100)---
    Where $\alpha$ (Alpha) is a **Risk Tolerance Factor** set by the user.
* **Outcome:** By adjusting $\alpha$, the system can recommend:
    1.  **Low $\alpha$ (Time-Averse):** The fastest possible route, ignoring delay risk.
    2.  **High $\alpha$ (Risk-Averse):** A more resilient route that might include longer scheduled layovers or less aggressive departure times to avoid high-risk segments.

***

## Attribution

This project was developed by **Ryan Myers**, owner of **RAM Operations Consulting LLC**.

***
