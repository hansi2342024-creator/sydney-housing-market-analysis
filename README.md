# Sydney Housing Market Analysis

This project provides a structured exploratory analysis of residential housing prices in Sydney, with a focus on spatial patterns, property types, and price distributions.

The analysis is based on transaction-level property data and is designed to uncover **structural relationships** rather than to predict short-term price movements.

---

## Project Objectives

The main goals of this project are to:

- Examine the distribution of housing prices in Sydney
- Analyse how property prices vary with distance from the CBD
- Compare price structures between houses and apartments
- Demonstrate robust exploratory data analysis (EDA) practices on real-world housing data

---

## Data Overview

The dataset contains residential property records with attributes including:

- Sale price
- Property type
- Suburb and distance to CBD
- Basic property characteristics

The data is treated as a **cross-sectional snapshot**, and the analysis focuses on spatial and structural patterns rather than time-series price growth.

---

## Key Findings

- Housing prices exhibit a strong right-skewed distribution, making median prices more robust than means.
- Property prices generally decrease as distance from the Sydney CBD increases.
- Houses consistently command higher median prices than apartments across all distance bands.
- Aggregated statistics can be sensitive to small sample sizes and outliers, particularly in outer distance bands.

---

## Methodological Notes

- Median prices are used instead of means to reduce sensitivity to extreme values.
- The analysis emphasises interpretability and robustness rather than predictive modelling.
- Results should be interpreted as descriptive insights rather than investment advice.

---

## Limitations and Future Work

- The dataset does not support detailed time-series analysis of price growth.
- Future extensions could incorporate longitudinal data to analyse recent price appreciation trends.
- Additional macroeconomic variables (e.g. interest rates, migration) could further enrich the analysis.

---

## Files

- `data_project.ipynb` — main analysis notebook
- `README.md` — project overview and documentation

---

## Disclaimer

This project is intended for educational and analytical purposes only and does not constitute financial or investment advice.
