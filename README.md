# # 🌾 Seasonal Agriculture Performance Analysis

### Crop Yield, Seasonal Trends & Agricultural Insights

## 📌 Project Overview

Agriculture plays an important role in food production and economic development. Agricultural performance varies across cropping seasons due to factors such as rainfall, temperature, soil conditions, irrigation methods and farming practices.

This project focuses on analysing agricultural performance across three major cropping seasons in India:

- Kharif
- Rabi
- Zaid

The project uses Python and data analytics techniques to examine agricultural data, understand data quality, and prepare the dataset for further analysis of crop yield, production and profitability.

## 🎯 Project Objectives

1. Analyse agricultural performance across Kharif, Rabi and Zaid seasons.
2. Compare crop yield and production across different crops and states.
3. Investigate the relationship between rainfall, temperature, soil conditions and crop productivity.
4. Examine the relationship between irrigation methods and crop yield.
5. Analyse cultivation costs, market prices, revenue and profitability.
6. Identify and handle missing values, duplicates, outliers and data inconsistencies.

## 📊 Dataset Description

The dataset contains **4,000 records and 28 columns** related to agricultural activities across different Indian states and cropping seasons.

It includes information about:

- Farm location and crop details
- Agricultural seasons
- Farm area and weather conditions
- Soil characteristics
- Fertilizer and pesticide usage
- Irrigation methods
- Crop yield and production
- Market price, cost, revenue and profit
- Water usage and efficiency
- Disease and pest risk

### Key Dataset Features

| Category | Variables |
|---|---|
| Farm details | Farm_ID, State, District, Crop |
| Seasonal details | Season |
| Environmental factors | Rainfall, Temperature, Humidity, Sunlight |
| Soil conditions | Soil pH, Soil Moisture |
| Agricultural inputs | Fertilizer, Pesticide, NPK |
| Performance | Yield, Production |
| Financial details | Cost, Revenue, Profit |
| Water management | Water Used, Water Efficiency |

## 🛠️ Tools and Technologies

- **Python** – Data analysis and preprocessing
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **Jupyter Notebook** – Development environment
- **GitHub** – Project documentation and version control

## 🧹 Data Cleaning and Preprocessing

The initial dataset was examined to understand its structure, data types, statistical summary and data quality.

The following preprocessing activities were performed:

### 1. Missing Value Analysis

Initially, 120 missing values were identified across three numerical columns:

| Column | Missing Values |
|---|---:|
| Rainfall_mm | 48 |
| Soil_Moisture_pct | 40 |
| Yield_Tonnes_Ha | 32 |

**Treatment performed:**

- Rainfall values were filled using median imputation.
- Soil moisture values were filled using median imputation.
- Yield values were filled using crop-wise median imputation to account for differences in yield across crop types.

### 2. Duplicate Checking

Duplicate records were checked using Pandas. No duplicate rows were identified.

### 3. Outlier Detection

The Interquartile Range (IQR) method was used to identify potential outliers.

- Initially, 302 potential yield outliers were identified using overall IQR limits.
- Crop-wise IQR analysis reduced the identified yield outliers to one.
- One Cotton record with a yield of 2.9 tonnes per hectare was excluded from the working dataset after investigation.

### 4. Categorical Data Checking

Categorical columns were examined for inconsistent values, spelling differences and unwanted leading or trailing spaces.

### 5. Final Data Validation

After the documented cleaning operations, the working dataset contained:

| Validation | Result |
|---|---:|
| Records | 3,999 |
| Columns | 28 |
| Missing values | 0 |
| Duplicate rows | 0 |

## 📁 Project Structure

```text
Seasonal-Agriculture-Performance-Analysis/
│
├── data/
│   └── agriculture_data.csv
│
├── Main Project.ipynb
│
└── README.md
```

## ▶️ How to Run the Project

1. Clone this repository:

```bash
git clone <your-repository-url>
```

2. Navigate to the project folder:

```bash
cd Seasonal-Agriculture-Performance-Analysis
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Main Project.ipynb` and run the notebook cells.

Update the dataset file path in the notebook to match your local project folder.

## 🚧 Project Status

**Current progress:** Data loading, initial inspection and data cleaning/preprocessing.

Further exploratory analysis and visualisations will examine seasonal performance, crop-wise yield, state-wise production, environmental factors and agricultural profitability.

## 👩‍💻 Author

**Anju Das M**

Aspiring Data Analyst

Skills: Python | Pandas | NumPy | SQL | Excel | Power BI

---

*This project is part of my Data Analytics learning journey and demonstrates practical application of data cleaning and preprocessing techniques to an agricultural dataset.*
