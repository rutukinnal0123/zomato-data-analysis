# Zomato Restaurant Intelligence Platform

An end-to-end Data Science and Analytics project that explores Bangalore's restaurant ecosystem using Python, SQL, Statistics, Machine Learning and interactive data visualization.

**Project Status:** In Development

## 1. Project Overview

The Zomato Restaurant Intelligence Platform aims to transform raw restaurant data into meaningful analytical insights and practical machine learning applications.

The project uses a Bangalore restaurant dataset containing approximately 51,717 records and 17 original columns. It focuses on understanding restaurant performance, ratings, cuisines, pricing, customer preferences represented by available restaurant attributes, and geographical distribution.

Rather than limiting the project to exploratory data analysis in notebooks, the goal is to develop a reproducible system with reusable Python modules, a PostgreSQL database, trained and serialized machine learning models, and an interactive Streamlit dashboard.

## 2. Business Problem

Restaurant information is available across multiple attributes, including ratings, cuisines, pricing, locations, online ordering and table booking.

However, extracting useful insights from this information requires systematic data processing and analysis.

This project aims to answer questions such as:

- Which locations have the highest concentration of restaurants?
- Which cuisines are most commonly available?
- How do restaurant ratings vary across locations and restaurant types?
- Is there an observable relationship between pricing and ratings?
- How do online ordering and table booking relate to restaurant characteristics?
- Can restaurants be grouped into meaningful segments?
- Can available restaurant features be used to estimate restaurant ratings?
- How can users discover restaurants based on their preferences?

## 3. Project Objectives

1. Perform systematic data cleaning and validation.
2. Build a reproducible data processing pipeline.
3. Store and query structured restaurant data using PostgreSQL.
4. Perform exploratory data analysis and statistical testing.
5. Develop meaningful restaurant features.
6. Apply machine learning to restaurant segmentation and rating prediction.
7. Build a content-based restaurant recommendation system.
8. Develop an interactive dashboard for exploring insights and predictions.
9. Save trained models and preprocessing pipelines for reuse.
10. Organize the project using modular and testable Python code.

## 4. Dataset

**Primary dataset:** Bangalore Zomato Restaurant Dataset

- Approximate records: 51,717
- Original columns: 17
- Data format: CSV
- Domain: Restaurant and food services
- Geographic scope: Bangalore, India

### Original dataset attributes

| Column | Description |
|---|---|
| url | Restaurant webpage URL |
| address | Restaurant address |
| name | Restaurant name |
| online_order | Online ordering availability |
| book_table | Table booking availability |
| rate | Restaurant rating |
| votes | Number of votes |
| phone | Restaurant contact number |
| location | Restaurant locality |
| rest_type | Restaurant type |
| dish_liked | Popular or liked dishes |
| cuisines | Cuisines offered |
| approx_cost(for two people) | Approximate cost for two |
| reviews_list | Restaurant review information |
| menu_item | Menu information |
| listed_in(type) | Restaurant listing category |
| listed_in(city) | Listing city |

*The original schema will be verified during the data audit. Actual cleaned columns and data types will be documented in the data dictionary.*

### Data source and licensing

The original dataset source, download URL, attribution requirements and license will be documented in `docs/DATA_SOURCE_REGISTER.md`.

Additional real datasets may be integrated in the future only when they provide relevant information and their relationships can be validated.

Unrelated datasets will not be artificially joined.

## 5. Project Architecture

The planned workflow is:

```text
Raw CSV Dataset
      |
      v
Data Ingestion and Validation
      |
      v
Data Cleaning and Preprocessing
      |
      v
Processed Dataset
      |
      +-----------------------+
      |                       |
      v                       v
PostgreSQL Database      Python Analytics
      |                       |
      v                       v
SQL Business Queries     EDA and Statistics
      |                       |
      +-----------+-----------+
                  |
                  v
          Feature Engineering
                  |
                  v
          Machine Learning
                  |
          +-------+-------+
          |               |
          v               v
    Clustering       Rating Prediction
          |               |
          +-------+-------+
                  |
                  v
        Saved Model Artifacts
                  |
                  v
      Recommendation System
                  |
                  v
        Streamlit Dashboard
```

## 6. Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python |
| Data manipulation | Pandas, NumPy |
| Database | PostgreSQL |
| SQL | Joins, CTEs, subqueries, window functions |
| Data visualization | Matplotlib, Seaborn, Plotly |
| Statistics | SciPy, statistical testing |
| Machine Learning | Scikit-learn |
| Model serialization | Joblib / Pickle |
| Application | Streamlit |
| Testing | Pytest |
| Version control | Git and GitHub |

## 7. Main Project Modules

### A. Data Engineering and Preprocessing

- CSV ingestion
- Data type validation
- Missing-value analysis and treatment
- Duplicate detection and handling
- Categorical data standardization
- Rating and cost cleaning
- Outlier investigation
- Reusable preprocessing functions
- Data quality reports

Raw data will be preserved separately from processed data.

### B. SQL and Database Analytics

PostgreSQL will be used to store structured restaurant information.

The project will demonstrate:

- Database and table creation
- Primary and foreign key constraints where appropriate
- Data insertion and retrieval
- Filtering and aggregation
- GROUP BY and HAVING
- SQL joins where relationships exist
- Subqueries
- Common Table Expressions
- Window functions
- CASE statements
- Indexing and query optimization

SQL queries will answer meaningful restaurant business questions rather than simply demonstrate syntax.

### C. Exploratory Data Analysis

Restaurant analysis will cover:

- Restaurant distribution across locations
- Rating distribution
- Cuisine popularity
- Restaurant types
- Approximate cost distribution
- Votes and popularity
- Online ordering availability
- Table booking availability
- Relationships between restaurant attributes

Each analysis will include a business question, visualization, observation and interpretation.

### D. Statistical Analysis

Statistical methods will be selected according to the available variables and their distributions.

Potential techniques include:

- Descriptive statistics
- Correlation analysis
- Hypothesis testing
- Chi-square tests
- Independent t-tests
- ANOVA
- Non-parametric tests
- Confidence intervals
- Effect sizes

Statistical conclusions will distinguish association from causation.

### E. Feature Engineering

Potential features include:

- Standardized restaurant ratings
- Cost-related features
- Cuisine-based features
- Location-based features
- Vote-based popularity features
- Restaurant service availability indicators

All features will be derived from genuine source information, with leakage checks before model training.

### F. Machine Learning

**1. Restaurant Segmentation**

K-Means clustering will be investigated to identify groups of restaurants with similar characteristics.

Planned methods:

- Feature selection
- Feature scaling
- Elbow method
- Silhouette score
- PCA visualization
- Cluster profiling
- Business interpretation

**2. Restaurant Rating Prediction**

Supervised learning will be used to estimate restaurant ratings from suitable available features.

Potential models:

- Baseline model
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

Evaluation will use appropriate metrics such as:

- MAE
- RMSE
- R²
- Cross-validation results

Final algorithms will be selected based on actual validation performance, not assumed accuracy.

### G. Restaurant Recommendation System

A content-based recommendation system will use available restaurant characteristics.

Users will be able to specify preferences such as:

- Location
- Cuisine
- Budget
- Minimum rating
- Restaurant type
- Online ordering
- Table booking

The system will filter and rank restaurants using actual dataset records.

### H. Interactive Dashboard

Streamlit will provide an interface for exploring the project's results.

Planned pages:

1. Project Overview
2. Restaurant Analytics
3. Cuisine Analysis
4. Location Analysis
5. Pricing and Rating Analysis
6. Statistical Analysis
7. Restaurant Segmentation
8. Rating Prediction
9. Restaurant Recommendations

Only completed and tested features will be included in the final application.

## 8. Reproducible Machine Learning Workflow

The project will separate model training from model inference.

### Model training

1. Load the processed dataset.
2. Validate required features.
3. Apply preprocessing.
4. Split the data.
5. Train candidate models.
6. Evaluate their performance.
7. Save the selected complete pipeline.

Example:

```python
import joblib

joblib.dump(
    trained_pipeline,
    "models/rating_model.joblib"
)
```

### Model inference

The application will load the saved pipeline instead of retraining the model whenever a user requests a prediction.

```python
import joblib

model = joblib.load(
    "models/rating_model.joblib"
)

prediction = model.predict(input_data)
```

The preprocessing steps will be included in the saved pipeline wherever appropriate to ensure consistent training and inference.

Model metrics, feature information, training configuration and model metadata will also be stored.

Only trusted model files will be loaded.

## 9. Planned Project Structure

```text
zomato-restaurant-intelligence/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
│
├── notebooks/
│   ├── 01_data_audit.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_restaurant_eda.ipynb
│   ├── 04_statistical_analysis.ipynb
│   ├── 05_feature_engineering.ipynb
│   ├── 06_restaurant_clustering.ipynb
│   ├── 07_rating_prediction.ipynb
│   └── 08_recommendation_system.ipynb
│
├── sql/
│   ├── schema.sql
│   ├── restaurant_analysis.sql
│   └── advanced_analytics.sql
│
├── src/
│   ├── data/
│   ├── database/
│   ├── preprocessing/
│   ├── features/
│   ├── analytics/
│   ├── statistics/
│   ├── models/
│   ├── recommendation/
│   └── utils/
│
├── models/
│   ├── rating_model.joblib
│   └── clustering_model.joblib
│
├── artifacts/
│   ├── metrics/
│   └── model_metadata/
│
├── dashboard/
│   ├── app.py
│   └── pages/
│
├── scripts/
├── tests/
│
├── docs/
│   ├── DATA_DICTIONARY.md
│   ├── DATA_SOURCE_REGISTER.md
│   ├── ARCHITECTURE.md
│   └── MODEL_DOCUMENTATION.md
│
├── requirements.txt
├── config.yaml
├── .env.example
├── .gitignore
└── README.md
```

The structure may be adjusted as implementation progresses. Unnecessary or empty modules will not be created.

## 10. Reproducibility and Testing

The project will follow reproducible development practices:

- Centralized configuration
- Fixed random seeds where applicable
- Reusable Python modules
- Version-controlled source code
- Consistent preprocessing pipelines
- Serialized model artifacts
- Model evaluation reports
- Data validation
- Logging and exception handling
- Unit tests using Pytest
- Documented environment setup

Large raw datasets and generated model files will be managed appropriately rather than committed blindly to GitHub.

## 11. Running the Project

The exact commands will be finalized once the scripts and application are implemented.

### Environment setup

```bash
git clone <repository-url>
cd zomato-restaurant-intelligence

python -m venv venv
```

Activate the environment and install dependencies:

```bash
pip install -r requirements.txt
```

### Database setup

Install PostgreSQL, create the project database and execute the provided SQL schema.

### Data processing

Run the documented ingestion and preprocessing scripts.

### Model training

Run the training scripts to generate validated model artifacts.

### Dashboard

```bash
streamlit run dashboard/app.py
```

The application will use saved models and processed data rather than retraining models on every launch.

## 12. Project Limitations

- The initial analysis uses a Bangalore restaurant dataset, not a complete Zomato transactional database.
- Customer-level order history is not currently available.
- Customer segmentation, RFM, churn prediction and customer lifetime value are therefore outside the initial scope.
- Revenue analysis cannot be performed without appropriate transaction and revenue information.
- Restaurant rating predictions are estimates based on observed historical features, not guarantees of future customer satisfaction.
- Recommendations are based on available restaurant attributes, not verified individual purchase histories.

These limitations will be updated if additional genuine datasets become available.

## 13. Future Improvements

- Integrate additional verified restaurant datasets.
- Add more geographical and restaurant metadata.
- Expand analytical coverage using new legitimate data sources.
- Improve model performance through validated feature engineering.
- Deploy the dashboard for public access.

## 14. Project Goals

The final objective is to create a well-structured, reproducible and practical Data Science project that demonstrates:

- Python programming and data processing
- SQL and relational database skills
- Exploratory and statistical analysis
- Machine learning and model evaluation
- Feature engineering
- Recommendation systems
- Interactive data visualization
- Software engineering and reproducibility

**The priority is correctness, meaningful analysis and working implementations—not the number of technologies or algorithms used.**
