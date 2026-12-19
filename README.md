# DataDynamos_04
# Spacecraft Anomaly Intelligence

## Project Overview

This project focuses on detecting and understanding spacecraft telemetry anomalies using data analysis and machine learning techniques.

The objective is to identify unusual patterns in satellite telemetry data, assign anomaly scores, and eventually provide interpretable alerts to support spacecraft health monitoring.

## Problem Statement

**PS03 – Spacecraft Anomaly Intelligence: Predicting Satellite Abnormalities from Telemetry**

The project aims to analyze multivariate telemetry data and identify abnormal spacecraft behavior.

## Round 1 – Data Collection and Exploratory Data Analysis

Round 1 focuses on understanding the telemetry dataset, checking data quality, and performing exploratory data analysis (EDA).

### Dataset

The working dataset contains:

- Telemetry channel information
- Timestamps
- Segment identifiers
- Telemetry values
- Labels and anomaly indicators
- Statistical features

### Data Files

| File | Description |
|---|---|
| `telemetry_round1_clean.csv` | Cleaned telemetry dataset |
| `telemetry_eda_features.csv` | Dataset containing features prepared for EDA |

### Work Completed

- Dataset loading and initial inspection
- Understanding dataset structure and columns
- Missing-value analysis
- Duplicate-record analysis
- Timestamp and numerical-value validation
- Channel-wise statistical analysis
- Anomaly distribution analysis
- Exploratory visualizations

### Data Quality Findings

- Missing values: 0
- Exact duplicate rows identified: 998
- Repeated channel-timestamp-segment combinations identified: 22,115
- Invalid timestamps: 0
- Infinite numerical values: 0

Repeated channel-timestamp-segment combinations require further investigation before deciding whether they should be removed.

## Repository Structure

```text
opssat/
├── README.md
├── Round1_Telemetry_EDA.ipynb
└── data/
    ├── telemetry_round1_clean.csv
    └── telemetry_eda_features.csv
```

## Project Status

**Round 1: Data Collection and Exploratory Data Analysis – In Progress**

Further stages will include anomaly detection, model development, explainability, and dashboard development.
