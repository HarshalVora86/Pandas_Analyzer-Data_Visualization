# 🚗 Pandas Analyzer & Data Visualization
### *An Interactive CLI-Based Sales Data Analysis Tool built with Python & Pandas*

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7%2B-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12%2B-4C72B0?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)

---

## 📌 Project Overview

> A fully interactive, menu-driven **Sales Data Analysis & Visualization** tool built in Python using a Jupyter Notebook. Designed to explore, clean, analyze, and visualize real-world sales datasets — demonstrated here with **BMW Global Sales Data (2018–2025)**.

This project showcases practical data analysis skills including **data loading**, **exploratory analysis**, **missing value handling**, **statistical summaries**, and **6 types of data visualizations** — all through a clean, user-friendly CLI interface.

---

## ✨ Features at a Glance

| # | Feature | Description |
|---|---------|-------------|
| 1 | 📂 **Load Dataset** | Load any CSV file dynamically at runtime |
| 2 | 🔍 **Explore Data** | View rows, columns, data types & basic info |
| 3 | ⚙️ **DataFrame Operations** | Math ops, combine & split dataframes |
| 4 | 🧹 **Handle Missing Data** | Detect, fill, drop or replace null values |
| 5 | 📊 **Descriptive Statistics** | Std dev, variance, aggregations & describe |
| 6 | 📈 **Data Visualization** | 6 chart types — bar, line, scatter, pie, histogram, stack |
| 7 | 💾 **Save Visualization** | Export any plot to PNG/JPG |
| 8 | 🚪 **Exit** | Graceful program exit |

---

## 🗂️ Dataset Used

**📁 `bmw_global_sales_2018_2025.csv`**

| Column | Type | Description |
|--------|------|-------------|
| `Year` | int | Sales year (2018–2025) |
| `Month` | int | Sales month (1–12) |
| `Region` | str | Geographic region |
| `Model` | str | BMW model name |
| `Units_Sold` | int | Number of units sold |
| `Avg_Price_EUR` | int | Average selling price in EUR |
| `Revenue_EUR` | int | Total revenue in EUR |
| `BEV_Share` | float | Battery Electric Vehicle share |
| `Premium_Share` | float | Premium segment share |
| `GDP_Growth` | float | Regional GDP growth rate |
| `Fuel_Price_Index` | float | Fuel price index |

> 📦 **3,072 rows × 11 columns** — Zero missing values ✅

---

## 🔁 Program Flow

```
START
  │
  ▼
┌─────────────────────────────┐
│   SalesDataAnalyzer Init    │
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│     Display Main Menu       │◄──────────────────┐
│  1-8 Options                │                   │
└────────────┬────────────────┘                   │
             │                                    │
     ┌───────┴────────┐                           │
     │  User Input    │                           │
     └───────┬────────┘                           │
             │                                    │
  ┌──────────▼──────────────────────────┐         │
  │         match choice                │         │
  ├─────────────────────────────────────┤         │
  │ 1 → load_data()                     │         │
  │ 2 → explore_data()                  │         │
  │ 3 → dataframe_operations()          │─────────┘
  │ 4 → clean_data()                    │  (loop continues)
  │ 5 → statistical_analysis()          │
  │ 6 → visualize_data()                │
  │ 7 → save_visualization()            │
  │ 8 → EXIT                            │
  └─────────────────────────────────────┘
```

---

## 📊 Visualization Types

```
visualize_data()
      │
      ├── 1. 📊 Bar Plot      → groupby column → sum → bar chart
      ├── 2. 📈 Line Plot     → groupby column → sum → line chart
      ├── 3. 🔵 Scatter Plot  → x col vs y col → scatter
      ├── 4. 🥧 Pie Chart     → value_counts() → pie
      ├── 5. 📉 Histogram     → numeric col → frequency bins
      └── 6. 🏔️  Stack Plot   → groupby → cumulative area chart
```

---

## 🏗️ Class Architecture

```
SalesDataAnalyzer
├── 📦 __init__(self)
│     └── self.df = None
│
├── 📂 load_data(file_path)
│     └── pd.read_csv() with error handling
│
├── 🔍 explore_data()
│     ├── head() / tail()
│     ├── columns / dtypes
│     └── df.info()
│
├── ⚙️  dataframe_operations()
│     ├── Math: sum, mean, max, min
│     ├── Combine: pd.concat()
│     └── Split: filter by value
│
├── 🧹 clean_data()
│     ├── isnull().sum()
│     ├── fillna(mean)
│     ├── dropna()
│     └── fillna(custom value)
│
├── 📊 statistical_analysis()
│     ├── describe()
│     ├── std() / var()
│     └── aggregate: sum, min, max, mean, count
│
├── 📈 visualize_data()
│     └── 6 chart types (bar/line/scatter/pie/hist/stack)
│
└── 💾 save_visualization()
      └── plt.savefig(filename)
```

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy pandas seaborn matplotlib jupyter
```

### Run the Notebook

```bash
# Clone the repo
git clone https://github.com/HarshalVara86/Pandas_Analyzer-Data_Visualization.git

# Navigate into the directory
cd Pandas_Analyzer-Data_Visualization

# Launch Jupyter
jupyter notebook Project_9.ipynb
```

### Usage

1. ▶️ Run **Cell 1** — imports
2. ▶️ Run **Cell 2** — loads the `SalesDataAnalyzer` class
3. ▶️ Run **Cell 3** — starts the interactive menu
4. 📂 Enter `1` to load your CSV dataset
5. 🎯 Use options `2–7` to explore, analyze and visualize!

---

## 📸 Screenshots — Full Program Walkthrough

### 1️⃣ Main Menu
> The program starts with a clean 8-option interactive menu

![Main Menu](S1.png)

---

### 2️⃣ Load Dataset
> Load any CSV file by providing the file path — handles errors gracefully

![Load Dataset](S2.png)

---

### 3️⃣ Explore Data — Basic Info
> Displays full DataFrame info: 3072 rows, 11 columns, all non-null, with data types

![Explore Data](S3.png)

---

### 4️⃣ DataFrame Operations — Mathematical Results
> Perform sum, mean, max, min on any numeric column instantly

![DataFrame Operations](S4.png)

---

### 5️⃣ DataFrame Operations — Code Structure
> Internal logic showing combine, split, and clean_data / statistical_analysis methods

![DataFrame Code](S5.png)

---

### 6️⃣ Handle Missing Data
> Detects and reports missing values — this dataset has zero nulls ✅

![Missing Data](S6.png)

---

### 7️⃣ Descriptive Statistics — Aggregate Functions
> Full statistical summary: sum, min, max, mean, count on any column

![Statistics](S7.png)

---

### 8️⃣ Data Visualization — Line Plot
> GDP Growth trend by Year (2018–2025) rendered as a line chart with styled markers

![Line Plot](S8.png)

---

### 9️⃣ Save Visualization
> Export any generated plot to a file with a custom filename

![Save Visualization](S9.png)

---

### 🔟 Exit
> Clean program exit with a goodbye message

![Exit](S10.png)

---

## 🛠️ Tech Stack

```
Python 3.10+
├── numpy        → numerical operations
├── pandas       → data loading, cleaning, analysis
├── matplotlib   → all chart rendering & saving
├── seaborn      → enhanced styling
└── jupyter      → interactive notebook environment
```

---

## 📁 Project Structure

```
Pandas_Analyzer-Data_Visualization/
│
├── 📓 Project_9.ipynb                  # Main Jupyter Notebook
├── 📊 bmw_global_sales_2018_2025.csv   # Sample dataset
├── 🖼️  S1.png  → Main Menu
├── 🖼️  S2.png  → Load Dataset
├── 🖼️  S3.png  → Explore Data
├── 🖼️  S4.png  → DataFrame Operations
├── 🖼️  S5.png  → Operations Code View
├── 🖼️  S6.png  → Missing Data Handler
├── 🖼️  S7.png  → Descriptive Statistics
├── 🖼️  S8.png  → Line Plot Visualization
├── 🖼️  S9.png  → Save Visualization
├── 🖼️  S10.png → Exit Screen
└── 📄 README.md                        # Project documentation
```

---

## 💡 Key Concepts Demonstrated

- ✅ **OOP in Python** — full class-based design with `SalesDataAnalyzer`
- ✅ **Pandas** — read_csv, groupby, fillna, dropna, describe, dtypes
- ✅ **Matplotlib** — bar, line, scatter, pie, histogram, stackplot
- ✅ **Error Handling** — FileNotFoundError, generic exception catch
- ✅ **Python match/case** — modern structural pattern matching (Python 3.10+)
- ✅ **Interactive CLI** — while loop menu with clean user input handling
- ✅ **Data Cleaning** — missing value detection, imputation, and removal

---

## 🙋 Author

**Harshal Vara**
[![GitHub](https://img.shields.io/badge/GitHub-HarshalVara86-181717?style=flat-square&logo=github)](https://github.com/HarshalVara86)

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify and distribute.

---

<div align="center">

⭐ **If you found this project helpful, please give it a star!** ⭐

*Built with ❤️ using Python & Pandas*

</div>
