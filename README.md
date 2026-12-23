# Chicago Airbnb Market Analysis

### Understanding Listing Characteristics, Pricing Patterns and Market Dynamics in Chicago's Short-Term Rental Market

## Project Overview

This project explores the Chicago Airbnb market using publicly available data from [Inside Airbnb](https://insideairbnb.com/).

The objective is to examine the characteristics of Airbnb listings, understand pricing patterns, investigate host and property performance, and identify market-level trends that help explain the dynamics of Chicago's short-term rental ecosystem.

Rather than focusing on an individual Airbnb host or organisation, the analysis adopts a **market-level perspective**, examining the broader landscape of short-term rentals in Chicago.

## Business Objectives

The project aims to address the following questions:

- What are the key characteristics of Airbnb listings across Chicago?
- How do listing prices vary across neighbourhoods and property types?
- What listing and host characteristics are associated with stronger market performance?
- How do availability, reviews and property attributes relate to listing performance?
- What insights can be derived to better understand competitive positioning within the Chicago Airbnb market?

## Dataset

**Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/)

The analysis uses publicly available Chicago Airbnb datasets, including:

| Dataset | Description |
|---|---|
| Listings | Listing attributes, prices, property types, room types and host information |
| Calendar | Listing availability and nightly pricing information |
| Reviews | Guest review records and review activity |

The datasets are subject to preprocessing, cleaning and transformation before analysis.

*Note: Raw datasets are not included in this repository. Please refer to Inside Airbnb for the original data.*

## Methodology

The project follows a structured analytical workflow:

1. **Data Collection:** Retrieval of publicly available Inside Airbnb datasets.
2. **Data Cleaning:** Handling missing values, inconsistent records, duplicates and outliers.
3. **Exploratory Data Analysis:** Investigating distributions, relationships and market-level patterns.
4. **Feature Engineering:** Creating relevant analytical variables and transformations.
5. **Statistical Analysis:** Examining associations between listing characteristics and performance indicators.
6. **Model Development:** Applying appropriate analytical and statistical techniques.
7. **Model Diagnostics:** Evaluating assumptions, multicollinearity and residual behaviour.
8. **Business Interpretation:** Translating analytical findings into meaningful market insights.

## Analytical Considerations and Assumptions

Certain limitations of the source data require explicit consideration:

- Review-based performance estimates rely on an assumed review rate of 50%.
- Average length-of-stay assumptions are used where relevant to estimate booking activity.
- Occupancy estimates are subject to a maximum occupancy cap of 70%.
- Calendar availability does not distinguish between nights booked by guests and nights blocked by hosts.

These assumptions are documented to ensure transparency and avoid overstating the precision of estimated market performance.

Statistical findings are interpreted in terms of associations rather than causal relationships.

## Repository Structure

```text
chicago-airbnb-market-analysis/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── Jupyter notebooks
│
├── src/
│   └── Python scripts
│
├── visualizations/
│   └── Analytical charts and figures
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Tools and Technologies

- **Python** – Data processing and analysis
- **Pandas** – Data manipulation
- **NumPy** – Numerical computing
- **Matplotlib & Seaborn** – Data visualisation
- **Scikit-learn / Statsmodels** – Statistical analysis and modelling, where applicable
- **Jupyter Notebook** – Exploratory analysis and documentation

## Key Findings

*To be updated upon completion of the final analysis.*

This section will summarise the most important market-level findings, statistical relationships and business implications derived from the analysis.

## Limitations

- The analysis depends on publicly available listing and review data.
- Review activity is not equivalent to actual booking activity.
- Calendar availability may include both booked and host-blocked nights.
- Estimated occupancy and revenue-related metrics depend on stated assumptions.
- Findings should be interpreted within the limitations of the underlying dataset.

## Project Context

This project was undertaken as part of an academic Business Data Management capstone, applying data analytics and statistical reasoning to a real-world market research problem.

## Data Source and Acknowledgements

Data sourced from [Inside Airbnb](https://insideairbnb.com/), an independent initiative that provides publicly accessible data about Airbnb listings around the world.

---

**Author:** Meghana Callur

**Project:** Chicago Airbnb Market Analysis

**Domain:** Business Analytics | Market Research | Data Science
