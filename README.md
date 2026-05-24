# 🎬 Netflix Business Strategy EDA

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](#)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Wrangling-150458.svg)](#)
[![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-E50914.svg)](#)

## 📌 What’s this?
This project is an exploratory data analysis of the Netflix catalog, designed to reverse-engineer the company's content strategy. Instead of just plotting variables, the goal was to extract business intelligence: When did Netflix expand most aggressively? Who are they targeting? And where are they producing their content to dominate the global streaming market?

## 🧹 The Data Pipeline
1. **Handling Missing Metadata** > A large portion of the dataset was missing `director`, `cast`, and `country` data. Instead of destroying the dataset size, I used imputation to fill these with 'Unknown'. 
2. **Critical Value Dropping** > Ran a null value audit and strictly dropped rows missing `date_added`, `rating`, or `duration`, logging the exact percentage of data lost to maintain statistical rigor.
3. **Datetime Engineering** > Stripped whitespace from the date column, converted it to Pandas Datetime objects, and extracted the exact year to track time-series acquisition trends.

## 📊 Key Insights & Screenshots

### 1. Format Strategy & The Expansion Era
[![Content Trends](screenshots/content_trends.png)](screenshots/content_trends.png)
> **Movies dominate.** Despite the cultural hype around Netflix Original series, nearly 70% of the catalog consists of movies. 
> **The 2019 Peak:** The timeline shows slow, steady growth until 2015, followed by an absolute explosion in content acquisition that peaked around 2019 before stabilizing.

### 2. Demographics, Hubs, and Genres
[![Demographics & Hubs](screenshots/demographics_hubs.png)](screenshots/demographics_hubs.png)
> **Targeting Adults:** The overwhelming majority of content is rated TV-MA, showing Netflix's primary focus on mature, adult-oriented programming rather than kids' content.
> **The Indian Market:** While the US is the undisputed king of content production, India sits firmly in second place, proving how critical the Indian market is to Netflix's global subscriber growth.

## 🚀 How to Run This Locally
1. Clone the repo: `git clone https://github.com/Rehanku/Netflix-eda.git`
2. Create a virtual environment: `python -m venv venv` and activate it: `source venv/bin/activate`
3. Install dependencies: `pip install pandas matplotlib seaborn`
4. Open `01_EDA.ipynb` and run all cells.

## 🧠 What I Learned
* Converting messy string columns into clean Datetime objects unlocks the ability to do highly accurate time-series analysis.
* Hardcoding color palettes (like Netflix's signature red and dark greys) makes a massive difference in how professional a presentation looks.
* You can combine lambda functions and string splitting `apply(lambda x: x.split(',')[0])` to extract the primary value out of a messy, comma-separated list.

---

## 📬 Let's Connect
**Rehan Khan**
* **LinkedIn:** [linkedin.com/in/rehanku](https://www.linkedin.com/in/rehanku)
* **GitHub:** [github.com/Rehanku](https://github.com/Rehanku)
