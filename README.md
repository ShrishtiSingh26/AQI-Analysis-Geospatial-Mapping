# AQI Analysis & Geospatial Mapping

## Overview

This project provides a comprehensive analysis and interactive visualization of **Air Quality Index (AQI)** data across Indian cities. Using exploratory data analysis, statistical modeling, and geospatial mapping, this project uncovers patterns in air pollution levels and their geographic distribution.

**Key Features:**
-  Data cleaning and imputation strategies for air quality data
-  Exploratory data analysis with statistical insights
-  Interactive geospatial mapping of AQI across India
-  Predictive modeling using machine learning algorithms
-  Comparative analysis of different analytical methods

##  Project Structure

```
├── AQI/                           # Analysis notebooks
│   ├── data-cleaning-imputation.ipynb    # Data preprocessing
│   ├── data-eda.ipynb                    # Exploratory analysis
│   ├── data-analysis-comparison.ipynb    # Comparative analysis
│   └── models.ipynb                      # Predictive models
├── mapping/                       # Geospatial visualization
│   ├── mapping.ipynb                     # Map generation
│   └── india_aqi_map.html                # Interactive map
├── datasets/                      # Data files
│   ├── city_day.csv                      # Raw measurements
│   ├── city_day_cleaned.csv              # Processed data
│   ├── city_day_with_coordinates.csv     # Geocoded cities
│   └── city_aqi_mapping_data.csv         # Aggregated mapping data
├── requirements.txt               # Python dependencies
└── README.md                      # This file
```

##  Datasets

| File | Description |
|------|-------------|
| `city_day.csv` | Raw daily pollutant readings per city (PM2.5, PM10, NO2, O3, etc.) with potential missing values |
| `city_day_cleaned.csv` | Cleaned and preprocessed data used throughout the analysis |
| `city_day_with_coordinates.csv` | City-level coordinates (latitude/longitude) for geospatial mapping |
| `city_aqi_mapping_data.csv` | Aggregated AQI data prepared for interactive visualizations |

**Original Dataset:** https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india

##  Quick Start

### Prerequisites
- Python 3.8+
- pip or conda

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd AQI-Analysis-Geospatial-Mapping
```

2. Create and activate a virtual environment:
```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS/Linux
python -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

### Running the Analysis

1. Launch Jupyter Lab or Notebook:
```bash
jupyter lab
# or
jupyter notebook
```

2. Follow the recommended notebook sequence:
   1. **`AQI/data-cleaning-imputation.ipynb`** — Understand data quality issues and imputation techniques
   2. **`AQI/data-eda.ipynb`** — Explore distributions, trends, and relationships
   3. **`AQI/data-analysis-comparison.ipynb`** — Compare analytical methods and time periods
   4. **`AQI/models.ipynb`** — Train and evaluate predictive models
   5. **`mapping/mapping.ipynb`** — Generate interactive geospatial visualizations

##  Dependencies

Key packages used in this project:
- **pandas** — Data manipulation and analysis
- **numpy** — Numerical computing
- **matplotlib** & **seaborn** — Data visualization
- **scikit-learn** — Machine learning algorithms
- **xgboost** & **lightgbm** — Gradient boosting models
- **joblib** — Model serialization

See `requirements.txt` for complete version details.

##  Interactive Map

The project generates an interactive HTML map (`mapping/india_aqi_map.html`) that visualizes:
- Geographic distribution of AQI levels across Indian cities
- Color-coded pollution severity
- City-level statistics and trends

Open the HTML file in your browser to explore the map interactively.
![alt text](image.png)

##  Notebook Descriptions

| Notebook | Purpose |
|----------|---------|
| **data-cleaning-imputation.ipynb** | Handle missing values, outlier detection, and data validation |
| **data-eda.ipynb** | Statistical summaries, distributions, correlations, and visualizations |
| **data-analysis-comparison.ipynb** | Benchmark different analytical approaches and methodologies |
| **models.ipynb** | Build and evaluate AQI prediction models using ML algorithms |
| **mapping.ipynb** | Create geospatial visualizations and interactive maps |

##  Key Insights

This analysis helps answer questions such as:
- Which Indian cities have the highest air pollution levels?
- What are the seasonal patterns in AQI?
- How do different pollutants correlate with each other?
- Can we predict future AQI levels?
- What geographic patterns exist in air quality?

##  Contributing

Contributions are welcome! If you find issues, have suggestions, or want to add features:
1. Open an issue to discuss proposed changes
2. Fork the repository
3. Create a feature branch
4. Submit a pull request


## 📚 Resources

- [WHO Air Quality Guidelines](https://www.who.int/publications/i/item/9789240034228)
- [India AQI Standards](https://www.indiaair.in/)
- [Folium Documentation](https://folium.readthedocs.io/en/latest/)
- [Leafmap Documentation](https://leafmap.org/)



---

**Last Updated:** May 2026

