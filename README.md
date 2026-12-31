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

 # Exploratory Data Analysis

The analysis was organized into the following sections:

## 1. Univariate Analysis

Crop distribution

State distribution

Seasonal distribution

Irrigation method distribution

Crop yield distribution

Rainfall distribution

Temperature distribution

Profit distribution

## 2. Bivariate Analysis

Rainfall vs. Crop Yield

Crop vs. Average Yield

Fertilizer Usage vs. Crop Yield

Crop vs. Agricultural Profit

Crop Yield Distribution Across Seasons

## 3. Multivariate Analysis

Relationship between rainfall, fertilizer usage and crop yield

Correlation analysis of agricultural variables

Soil pH, soil moisture and crop yield comparison

## 4. GroupBy Analysis

Average crop yield by state

Average profit by state

Average rainfall by state

Total production by state

## 5. Pivot Table Analysis

Average profit by crop and season

Average crop yield by irrigation method and crop

# 🔍 Key Findings

The analysis revealed several interesting patterns in the dataset:

**Crop Distribution:** Rice had the highest representation among the crops in the dataset.

**Seasonal Distribution:** Kharif accounted for the largest share of agricultural records, followed by Rabi and Zaid.

**Crop Yield:** Sugarcane recorded the highest average yield, while Pulses recorded the lowest.

**Profitability:** Sugarcane and Chilli showed the highest average profits among the crops.

**Profit and Loss:** Approximately 50.84% of records were profit-making, while 49.16% recorded losses.

**State Performance:** Punjab recorded the highest average crop yield, average profit and total production among the states analyzed.

**Rainfall and Yield:** The correlation between rainfall and crop yield was approximately +0.029, indicating a very weak positive linear relationship.

**Fertilizer and Yield:** Fertilizer usage showed an almost negligible linear correlation with crop yield.

**Seasonal Profitability:** Sugarcane and Chilli recorded positive average profits across all three seasons.

**Irrigation Analysis:** Sugarcane showed substantially higher average yield across irrigation methods compared with the other crops.

Note: These findings describe the dataset and do not establish causal relationships between agricultural factors and crop performance.

## 📈 Visualizations

The project includes different visualization techniques to explore agricultural patterns:

Histograms

Count plots

Bar charts and horizontal bar charts

Scatter plots

Box plots

Violin plots

Heatmaps

Grouped and stacked bar charts

Donut charts

A consistent green colour theme was used throughout the visualizations to reflect the agricultural domain.

## 🌱 Key Insights

1. **Crop Yield:** Average yield was 5.27 tonnes/hectare, with considerable variation across farming records.
2. **Crop Profitability:** Sugarcane and chilli showed the highest reported profit values, while pulses, maize, rice and wheat recorded negative values.
3. **Farm Profitability:** 2,033 records were profitable, whereas 1,966 resulted in losses.
4. **State Performance:** Punjab recorded the highest production, while Punjab and Maharashtra showed the highest reported state-wise profit values.
5. **Correlation Analysis:** Rainfall and fertilizer usage showed almost no linear correlation with crop yield.
6. **Outlier Analysis:** Crop-wise IQR analysis reduced identified outliers from 302 to 1.

## 💡 Recommendations

- Adopt crop-specific cultivation practices to improve yield.
- Consider profitable crops based on local conditions and market demand.
- Improve cost management to reduce farm-level losses.
- Develop region-specific agricultural strategies.
- Consider multiple environmental and soil factors when managing crop productivity.
- Use crop-wise analysis for better agricultural planning.

## ⚠️ Project Limitations

- The dataset covers only 3,999 farming records across selected states and crops.
- Limited historical data restricts long-term trend analysis.
- Correlation does not establish cause-and-effect relationships.
- External factors such as market fluctuations and government policies are not fully considered.
- Regional farming and climatic variations may not be completely represented.

## 🎯 Conclusion

This project explored agricultural productivity, crop yield and profitability using Python. The analysis identified variations in crop performance and regional profitability, along with considerable farm-level financial losses. It highlighted the importance of crop-specific practices, cost management and region-based agricultural planning. Overall, the project demonstrates how data analytics can support informed agricultural decisions and improve farming sustainability.

## 📁 Project Files

The repository contains:

Main Project.ipynb – Jupyter Notebook containing data cleaning, exploratory analysis, visualizations and findings.

Cleaned_Dataset.csv – Processed dataset used for analysis.

README.md – Project documentation.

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



## 👩‍💻 Author

**Anju Das M**

Aspiring Data Analyst

Skills: Python | Pandas | NumPy | SQL | Excel | Power BI

---

*This project is part of my Data Analytics learning journey and demonstrates practical application of data cleaning and preprocessing techniques to an agricultural dataset.*
