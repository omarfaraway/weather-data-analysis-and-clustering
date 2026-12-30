# Weather Data Analysis and Clustering

## Overview

This project explores historical weather data from three locations in the Grenoble region: Grenoble, Chamrousse, and Voiron.

We developed this project as part of our Master's degree in Artificial Intelligence at Université Grenoble Alpes. Our goal was to collect and analyse weather data and use unsupervised machine learning to identify common weather patterns across the three locations.

## Dataset

The weather data was collected using the Open-Meteo Historical Weather API.

- **Period:** October 2024 – September 2026
- **Hourly observations:** 52,560
- **Daily weather profiles:** 2,190
- **Locations:** Grenoble, Chamrousse, and Voiron

The dataset contains five weather variables: temperature, relative humidity, precipitation, wind speed, and snow depth.

## Methodology

The project was divided into several steps:

1. Collecting historical weather data through a REST API.
2. Cleaning the dataset and checking data quality.
3. Exploring and visualising the data.
4. Aggregating hourly observations into daily profiles.
5. Standardising features and applying K-Means clustering.
6. Comparing clustering results using the Silhouette Score.
7. Analysing and interpreting the identified weather patterns.

## Results

We tested different numbers of clusters to determine which configuration best suited our dataset.

| Number of clusters | Silhouette Score |
|--------------------|------------------|
| 2 | **0.421** |
| 3 | 0.283 |
| 4 | 0.317 |
| 5 | 0.335 |
| 6 | 0.309 |

The model with two clusters achieved the highest Silhouette Score:

- **Cluster 0:** Cold and snowy weather conditions.
- **Cluster 1:** Other weather conditions.

Interestingly, most observations in the first cluster came from Chamrousse, which makes sense given its mountainous location.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- REST API
- Apache Parquet

## Project Structure

| File | Description |
|------|-------------|
| `Results/acquisition.ipynb` | Data collection |
| `Results/M2_Cleaning.ipynb` | Data cleaning and exploratory analysis |
| `Results/M3_Final.ipynb` | Clustering and model evaluation |
| `Results/acquisition_log.json` | Data acquisition metadata |
| `Results/data_card.md` | Dataset documentation |
| `Results/findings.md` | Main findings from exploratory analysis |

## Limitations

Our analysis is limited to three locations and two years of historical data. Including more locations and a longer observation period could help identify more diverse weather patterns and improve the generalisability of the results.

## Authors

- Omar Farhat
- Omar Fathi

*MSc Artificial Intelligence — Université Grenoble Alpes (2026–2027)*
