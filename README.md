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
| [01_acquisition.ipynb](notebooks/01_acquisition.ipynb) | Data collection |
| [02_cleaning.ipynb](notebooks/02_cleaning.ipynb) | Data cleaning and exploratory analysis |
| [03_clustering.ipynb](notebooks/03_clustering.ipynb) | Clustering and model evaluation |
| [acquisition_log.json](docs/acquisition_log.json) | Data acquisition metadata |
| [data_card.md](docs/data_card.md) | Dataset documentation |
| [findings.md](docs/findings.md) | Main findings from exploratory analysis |

## Getting Started

The notebooks were tested with Python 3.12.14.

Clone the repository:

```bash
git clone https://github.com/omarfaraway/weather-data-analysis-and-clustering.git
cd weather-data-analysis-and-clustering
```

Install the dependencies in a dedicated Python environment:

```bash
python -m pip install -r requirements.txt
```

Run the notebooks in the following order:

1. [Data acquisition](notebooks/01_acquisition.ipynb)
2. [Data cleaning and exploration](notebooks/02_cleaning.ipynb)
3. [Clustering and evaluation](notebooks/03_clustering.ipynb)

The historical dataset is already available in the `data/` directory,
so the cleaning and clustering notebooks can be executed without
repeating the API requests.

To execute the notebooks from the terminal:

```bash
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 notebooks/02_cleaning.ipynb
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 notebooks/03_clustering.ipynb
```

## Reproducibility

All three notebooks were successfully executed on Windows
using Python 3.12.14. The validated clustering results contain
2,190 daily weather profiles, with 235 observations in cluster 0
and 1,955 observations in cluster 1.

## Limitations

Our analysis is limited to three locations and two years of historical data. Including more locations and a longer observation period could help identify more diverse weather patterns and improve the generalisability of the results.

## Authors

- Omar Farhat
- Omar Fathi

*MSc Artificial Intelligence — Université Grenoble Alpes (2026–2027)*
