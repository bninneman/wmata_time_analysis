# DC Metro Travel Time Analysis

## Interactive Notebook

[View the Interactive DC Metro Analysis](https://bninneman.github.io/wmata_time_analysis/wmata_time_analysis.html)

## Project Overview

This project examines travel times, distances, and peak fares for trips originating from Ronald Reagan Washington National Airport (DCA) across the Washington Metropolitan Area Transit Authority (WMATA) Metrorail system. The goal is to investigate the factors associated with Metro travel times and evaluate how useful different trip and station characteristics are for predicting the time required to reach destinations throughout the DC metropolitan area.

Using data collected through the WMATA API, this project combines data collection, exploratory data visualization, and predictive modeling to better understand travel patterns and the utility of the DC Metro system for airport travelers.

## Data Collection

Data were collected using the **WMATA API**, specifically two endpoints:

- **Station Information (`jStations`):** Retrieved station names, states, station codes, and primary Metro lines.
- **Station-to-Station Information (`jSrcStationToDstStationInfo`):** Retrieved peak fares, composite travel distances, and estimated travel times for trips originating at Reagan National Airport.

The two datasets were combined using station codes to create a unified dataset containing station characteristics and corresponding trip information.

### Variables

| Variable | Description |
|---|---|
| Name | Destination Metro station |
| State | State or district where the station is located |
| Code | WMATA station identification code |
| Line | Primary Metro line serving the station |
| Fare | Peak-time fare from Reagan National Airport |
| Distance | Composite travel distance in miles |
| Time | Estimated travel time in minutes |

## Exploratory Data Analysis

Three interactive Plotly visualizations were developed to examine relationships and patterns within the dataset:

1. **Travel Time by Travel Distance and Metro Line:** A line chart examining the relationship between travel time and distance, differentiated by Metro line.
2. **Travel Time by Fare Price:** A scatterplot illustrating the relationship between peak fare prices and travel times, with individual stations identified through hover information.
3. **Distribution of Travel Times by State:** Boxplots comparing travel time distributions across DC, Maryland, and Virginia.

These visualizations provide an overview of geographic and trip-related differences in Metro travel times.

## Predictive Modeling

Two linear regression models were developed to investigate which characteristics provide greater predictive power when estimating Metro travel times.

**Model 1: Geographic and Service-Related Characteristics**

- Predictors: State and Metro line
- Outcome: Travel time
- Purpose: Examine whether geographic location and Metro line membership help explain differences in travel times.

**Model 2: Trip-Specific Characteristics**

- Predictors: Peak fare and composite travel distance
- Outcome: Travel time
- Purpose: Examine whether quantitative trip characteristics provide a stronger explanation of travel time variation.

Both models used a consistent 70/30 training-testing split, the same random state, standardization procedure, and linear regression algorithm to facilitate direct comparison.

### Model Results

| Evaluation Metric | Model 1: State & Line | Model 2: Fare & Distance |
|---|---:|---:|
| R² | 0.806 | 0.934 |
| Mean Squared Error (MSE) | 41.282 | 13.930 |

The second model, using fare and distance, demonstrated stronger predictive performance, achieving a higher R² and lower MSE. These findings suggest that quantitative trip characteristics provide more useful information for predicting Metro travel times than geographic location and primary Metro line alone.

## Tools & Technologies

- **Python:** Data manipulation, API requests, and predictive modeling
- **Pandas & NumPy:** Data collection, cleaning, and organization
- **Plotly Express:** Interactive data visualization
- **Scikit-learn:** Linear regression, standardization, and model evaluation
- **WMATA API:** Source of Metro station and trip information
- **Jupyter Notebook:** Data analysis and project documentation

## Limitations & Future Research

This analysis is limited by its relatively small dataset and its focus on trips originating from Reagan National Airport. Additionally, the analysis uses estimated travel times and peak fares rather than observed passenger travel behavior.

Future research could expand the dataset to include trips originating from every Metro station, allowing for a more comprehensive examination of travel patterns, route characteristics, and differences across the entire Metrorail system.

## Repository Contents

wmata_time_analysis.ipynb – Jupyter Notebook containing the analysis and code.
wmata_time_analysis.html – Interactive HTML version of the notebook.
requirements.txt – Required Python packages.

