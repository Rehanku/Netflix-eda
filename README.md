# 📺 Netflix Content Strategy & Trend Analysis

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data_Wrangling-150458.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c.svg)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4E9A06.svg)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue.svg?logo=linkedin)](https://www.linkedin.com/in/rehanku)

## 📌 What’s this?
An exploratory data analysis on Shivam Bansal's legendary Netflix dataset containing ~8.8k titles. The objective was to analyze Netflix's evolving content strategy, track historical acquisition trends, and map out their target audience demographics across global production hubs.

## 🧹 The Data Pipeline
1. **Handling Massive Text Missingness** >    The `director`, `cast`, and `country` columns had massive holes. Dropping them would delete over 30% of the dataset, so I strategically imputed them with `"Unknown"`. 
2. **Type Casting & Extraction** >    Converted the string-based `date_added` column into a proper mathematical `datetime` object and extracted `year_added` for timeline trends.
3. **Array Splitting (String Manipulation)** >    Since columns like `listed_in` (genres) and `country` contained multiple values comma-separated, I built lambda functions to isolate the *primary* genre and *primary* country for clean statistical aggregation.

## 📊 Key Insights & Visualizations

### 1. The Content War: Movies vs TV Shows
*(Insert Movie vs TV Show Pie Chart Here)*
> Movies heavily dominate the total historical catalog volume, outnumbering TV shows roughly 2-to-1 on the platform.

### 2. The Golden Era & The Pandemic Crash
*(Insert Trend Line Chart Here)*
> Acquisition hit an absolute exponential peak in **2019**. Right after, a sharp drop-off occurs in 2020/2021—perfectly illustrating the real-world impact of global pandemic production freezes on Netflix's supply chain.

### 3. Target Demographics & Global Hubs
*(Insert Ratings & Countries Charts Here)*
> **TV-MA** is the undisputed king of maturity ratings, showing Netflix's heavy focus on adult audiences. Geographically, while the US leads, India sits securely as the #2 content producer on the platform.

### 4. The Genre Engine
*(Insert Genre Bar Chart Here)*
> **Dramas** are the single most produced primary category, proving to be the high-ROI, highly binge-able core of the subscription model.

## 🚀 How to Run This Locally
1. Clone the repo  
   ```bash
   git clone https://github.com/Rehanku/Netflix-eda.git
   cd Netflix-eda
   ```
2. Activate the environment
   ```bash
   source .venv/bin/activate
   ```
3. Launch `netflix_analysis.ipynb` in VS Code and run all cells.
