# Problem Statement: Predictive Maintenance for Turbofan Engines

## 1. Problem Statement

Unplanned engine failures in aviation and industrial settings cause significant costs through emergency maintenance, operational downtime, collateral damage to adjacent components and (in safety critical applications) risk to human life. Traditional maintenance strategies rely on fixed-interval schedules (preventive maintenance), which leads to either premature part replacement (wasted component life) or late intervention (unexpected failure).

## 2. ML Task Definition

Given multivariate sensor readings from a turbofan engine operating under known conditions, classify whether the engine will fail within the next 30 operational cycles.

This is a binary classification task:

- Positive class (label = 1): Engine will fail within the 30 cycles -> action required
- Negative class (label = 0): Engine has more than 30 cycles remaining useful life -> no action required

The warning window of 30 cycles is chosen to reflect a realistic maintenance scheduling constraint: intervention requires sufficient lead time for parts procurement, crew scheduling and operational planning.

## 3. Data Source

Dataset: NASA CMAPSS Jet Engine Simulated Data
Data Source: https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data
Reference: A. Saxena, K. Goebel, D. Simon, and N. Eklund, ‘Damage Propagation Modeling for Aircraft Engine Run-to-Failure Simulation’, in the Proceedings of the 1st International Conference on Prognostics and Health Management (PHM08), Denver CO, Oct 2008.

The dataset contains run-to-failure simulations of turbofan engines with:
- time, in cycles
- 3 operation settings variables
- different engines for each time series
- included contaminated sensor noise

FD001 (100 train engines, 100 test engines, single operating condition, single fault mode) is used as the primary subset. FD002/FD003/FD004 introduce multi-condition and multi-fault complexity and can serve as extension experiments.

## 4. Stakeholder & Consumer

Simulated Stakeholder: Maintenance operations teams at an airline.
Model consumer: Monitoring system that ingests the latest sensor snaphshot for each engine in a fleet and flags engines requiring maintenance within the next 30 cycles. The output is consumed either by a dashboard for human review or by an automated alerting system.

## 5. Success Criteria

Recall: >= 0.90 (Missing a true failure is the highest cost-outcome. The model must catch at least 90% of impending failures.)
Precision: >=0.75 (False alarms trigger unnecessary maintenance. Keeping precision above 75% ensures operational trust and avoids alert fatigue.)

Cost assumption: A missed failure is estimated to cost approximately 20x more than a false alarm. This ratio informs threshold tuning and evaluation emphasis.

## 6. Out of Scope

- Real-time streaming data ingestion
- Multi-model ensembles or stacking
- Cloud deployment
- Retraining automation