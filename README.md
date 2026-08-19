# Deepwater Field & Lease Analysis 🛢️

## Overview

This project explores an offshore petroleum field and lease dataset
using Python-based data analysis.

The analysis investigates field development timelines, offshore water
depth, operator representation, geographic distribution and lease
timelines.

## Objectives

- Analyze the time between field discovery and first production
- Examine the distribution of offshore water depths
- Identify the most frequently represented operators
- Analyze field distribution across areas
- Examine lease timelines
- Investigate the relationship between water depth and development time
- Demonstrate data cleaning and visualization techniques

## Dataset

The dataset contains 698 records and 12 original variables describing
offshore petroleum fields and leases.

Key variables include:

- Field
- Lease
- Area
- Block
- Water Depth
- Operator
- Discovery Date
- First Production Date
- Lease Dates

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab

## Key Findings

- Average field water depth: approximately 4,005 ft
- Median field water depth: approximately 3,746 ft
- Average discovery-to-production time: approximately 8.15 years
- Median discovery-to-production time: approximately 6.46 years
- Water depth vs development-time correlation: -0.146
- Shell Offshore Inc. was the most frequently represented operator
- MC was the most represented area

## Data Quality

The dataset contains missing values in several variables.
Lease expiration dates, in particular, are missing for 356 records.

Analyses involving incomplete variables were therefore performed only
on records with the necessary data available.

## Conclusion

The analysis demonstrates how Python can be used to clean, explore,
visualize and interpret petroleum engineering data.

The results also demonstrate the importance of considering data quality
and avoiding unsupported conclusions when interpreting engineering
datasets.

## Author

Petroleum Engineering Student | Python & Data Analysis
