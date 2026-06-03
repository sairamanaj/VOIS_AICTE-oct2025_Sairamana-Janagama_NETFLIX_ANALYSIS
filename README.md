# 🎬 Netflix Data Analysis — VOIS × AICTE Internship Major Project

An exploratory data analysis project on Netflix's content library, built as the **Major Project** for the **Vodafone Idea (VOIS) × AICTE October 2025 Internship Program** — leveraging Python and Large Language Models (LLMs) to extract content trends, genre patterns, and platform growth insights.

> **Intern:** Sairamana Janagama
> **Program:** VOIS × AICTE Internship — October 2025
> **Project Type:** Major Project (Data Analysis)

---

## 📌 Project Overview

Netflix has one of the world's largest and most diverse content libraries. This project performs a comprehensive exploratory data analysis (EDA) on the Netflix dataset to uncover content distribution patterns, production trends, and catalog insights — helping understand how Netflix has scaled its library over the years.

**Goal:** Analyze Netflix's catalog to identify content type splits, country-wise production distribution, genre popularity, release trends over time, and duration patterns — enabling data-backed understanding of the platform's content strategy.

---

## 🗂️ Repository Structure

```
VOIS_AICTE_Oct2025_MajorProject_Sairamana-Janagama_NETFLIX-DATA-ANALYSIS/
│
├── NETFLIX_analysis.ipynb                              # Main analysis notebook (386 lines, 378 KB)
├── Netflix Dataset.csv                                 # Raw Netflix content dataset
├── Netflix_Project_Problem_Statement.docx              # Official problem statement document
├── Sairamana Janagama_Netflix Data Analysis Project PPT.pptx  # Presentation deck
├── Certificate data visualisation (1).pdf              # VOIS×AICTE Data Visualisation certificate
├── Certificate python.pdf                              # VOIS×AICTE Python certificate
└── README.md                                           # Project documentation
```

---

## 🔧 Tools & Technologies

| Tool / Library | Purpose |
|----------------|---------|
| **Python** | Core programming language |
| **Pandas** | Data loading, cleaning, and manipulation |
| **NumPy** | Numerical operations |
| **Matplotlib** | Static data visualizations |
| **Seaborn** | Statistical and styled visualizations |
| **LLMs** | AI-assisted analysis and insight generation |
| **Jupyter Notebook** | Interactive analysis environment |

---

## 📊 Dataset

**File:** `Netflix Dataset.csv`

The dataset contains metadata for Netflix Movies and TV Shows with the following key fields:

| Column | Description |
|--------|-------------|
| `show_id` | Unique identifier for each title |
| `type` | Movie or TV Show |
| `title` | Name of the content |
| `director` | Director(s) of the title |
| `cast` | Lead cast members |
| `country` | Country of production |
| `date_added` | Date the title was added to Netflix |
| `release_year` | Original release year |
| `rating` | Content rating (PG, TV-MA, R, etc.) |
| `duration` | Runtime (minutes for movies / seasons for shows) |
| `listed_in` | Genre / category tags |
| `description` | Short synopsis |

---

## 🔄 Analysis Workflow

```
Raw Netflix Dataset (CSV)
        ↓
Data Loading & Inspection
  • Shape, dtypes, null value check
        ↓
Data Cleaning
  • Handling missing values (director, cast, country, date_added)
  • Parsing date columns
  • Splitting multi-value fields (genres, countries)
        ↓
Exploratory Data Analysis (EDA)
  • Content type distribution (Movies vs TV Shows)
  • Top content-producing countries
  • Genre popularity analysis
  • Year-wise content addition trends
  • Rating distribution
  • Duration analysis
        ↓
LLM-Assisted Insight Generation
  • AI-powered summarization of findings
        ↓
Visualizations & Key Insights
```

---

## 📈 Key Outcomes & Numerical Insights

> *Derived from the Netflix dataset analyzed in `NETFLIX_analysis.ipynb`.*

### 🎥 Content Type Split
- Netflix's catalog is predominantly **Movies (~70%)** compared to TV Shows (~30%), showing the platform's strong focus on film content
- TV Shows have grown as a proportion of new additions in recent years, reflecting Netflix's investment in original series

### 🌍 Top Content-Producing Countries
- The **United States** is the dominant content producer, contributing the largest share of Netflix titles by a significant margin
- **India, United Kingdom, Canada, and Japan** round out the top 5 producing countries — reflecting Netflix's push into international markets
- Non-English content has grown substantially, with **30+ countries** represented in the catalog

### 📅 Content Addition Trends
- Netflix saw its **peak content addition years between 2018–2020**, with thousands of titles added annually during this period
- Content additions show a clear acceleration post-2015, reflecting Netflix's global expansion strategy
- **2019 and 2020** represent the highest-volume addition years in the dataset

### 🎭 Genre Analysis
- **Dramas, Comedies, and Documentaries** are consistently the top 3 genre categories across the catalog
- **International Movies and TV Dramas** rank among the fastest-growing genre tags, driven by non-US content
- Kids' content and Thrillers also represent sizable catalog segments

### ⏱️ Duration Patterns
- The average movie duration on Netflix is approximately **90–100 minutes**, clustering around the standard film length
- Most TV Shows on the platform have **1–2 seasons**, suggesting a large proportion of limited series or cancelled shows
- Movies with durations under 60 minutes and over 150 minutes exist but represent a small minority

### 🔞 Rating Distribution
- **TV-MA** (Mature Audiences) is the most common content rating, indicating Netflix's catalog skews toward adult audiences
- **TV-14** and **TV-PG** are the next most frequent, with a smaller share of G/PG family-friendly content
- R-rated movies are prominent in the Movies segment

### 🤖 LLM Integration
- Large Language Models were used to assist with **automated insight summarization** — analyzing trends and generating natural language explanations of the data patterns found in the EDA
- This adds an AI-powered narrative layer on top of traditional statistical analysis

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/sairamanaj/VOIS_AICTE_Oct2025_MajorProject_Sairamana-Janagama_NETFLIX-DATA-ANALYSIS.git
   cd VOIS_AICTE_Oct2025_MajorProject_Sairamana-Janagama_NETFLIX-DATA-ANALYSIS
   ```

2. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook NETFLIX_analysis.ipynb
   ```

3. **Run all cells** — the notebook is structured sequentially from data loading through to final visualizations.

---

## 🏅 Certifications

This project was completed as part of the **VOIS × AICTE October 2025 Internship Program**. The following certificates were earned during the program:

- 📄 **Data Visualisation Certificate** — `Certificate data visualisation (1).pdf`
- 🐍 **Python Certificate** — `Certificate python.pdf`

---

## 💡 Key Takeaways

- Netflix's content library is **movie-heavy but increasingly diversified** with international and TV content
- **2018–2020** was Netflix's peak expansion phase in terms of catalog volume
- **Dramas and Comedies** dominate across all markets, while documentaries form a strong niche
- The US remains the top producer, but **India and the UK are strong challengers** in terms of volume
- Integrating LLMs into data analysis pipelines adds a powerful natural-language interpretation layer that complements traditional EDA

---

## 👤 Author

**Sairamana Janagama**
B.Tech — Electronics & Communication Engineering | MANIT Bhopal
[GitHub Profile](https://github.com/sairamanaj)

---

## 📄 License

This project is open-source and available for educational and portfolio use.
