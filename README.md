# Netflix Content Analysis — Power BI Dashboard

An end-to-end **Netflix Content Analytics** project built in **Microsoft Power BI** using an Excel dataset (`Netflix_Analytics.xlsx`). The report explores Netflix's catalog across **1,200 titles**, **29 countries**, and **16 genres** (added between **2015 and 2025**, with release years spanning **1990–2025**), structured across three interactive dashboard pages.

---

## Project Structure

```text
Netflix Analysis/
├── Netflix_Analytics.xlsx   # Source dataset (sheet: Netflix_Content, 1,200 rows × 12 columns)
├── netflix.pbix             # Power BI Desktop report & data model
├── 1_overview_page.png      # Page 1: Netflix Content Overview
├── 2_Genre_page.png         # Page 2: Genre & Content Strategy
├── 3country_page.png        # Page 3: Country & Strategy
├── modeling.png             # Power BI Data Model diagram
└── README.md                # Project documentation
```

---

## Key Metrics & Findings

| Metric | Value |
| :--- | :--- |
| **Total Titles** | `1,200` |
| **Movies** | `808` (`67.33%`) |
| **TV Shows** | `392` (`32.67%`) |
| **Countries Represented** | `29` |
| **Genres Covered** | `16` |
| **Average Movie Duration** | `104.79 min` |
| **Release Year Span** | `1990 – 2025` |
| **Catalog Additions Span** | `2015 – 2025` (peak of `129` titles added in `2024`) |

- **Format Split:** Movies account for roughly two-thirds (`67.33%`) of the catalog, while TV Shows make up the remaining third (`32.67%`).
- **Top Genres:** `Action` (`163`), `Adventure` (`154`), `Romantic Movies` (`153`), `Sports Movies` (`153`), and `Sci-Fi` (`150`) lead the catalog.
- **Audience Rating Mix:** Titles are fairly balanced across `Kids` (`239`), `Family` (`227`), `Teen` (`217`), `Mature` (`206`), and `General` (`204`), with `Other` (`104`) and `Unknown` (`3`).
- **Top Countries:** `France` (`99`), `United Kingdom` (`92`), `Italy` (`89`), `United States` (`88`), and `Spain` (`86`) have the highest title counts.

---

## Dataset & Data Model

### Source Data (`Netflix_Analytics.xlsx`)
The `Netflix_Content` worksheet contains **1,200** records with the following 12 columns:
- `show_id`, `title`, `type`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`

### Power BI Data Model (`modeling.png`)
To handle multi-valued attributes (`listed_in` and `country`) and time-intelligence filtering cleanly, the model uses a central fact table connected to dimension and bridge tables:

- **`Netflix_Content`** *(Fact Table)* — Core title records along with parsed duration fields (`duration_value`, `duration_unit`).
- **`Dim_date`** *(Date Dimension)* — `Date`, `Month`, `Month Name`, `Quater`, and `Year` linked `1:*` to `Netflix_Content`.
- **`Bridge_genre`** *(Bridge Table)* — Normalized `(show_id, listed_in)` pairs linked `1:*` from `Netflix_Content` for accurate genre slicing.
- **`Bridge_country`** *(Bridge Table)* — Normalized `(show_id, country)` pairs linked `1:*` from `Netflix_Content` for accurate country slicing.
- **`all_measures`** *(Measures Table)* — Houses the DAX measures used across visuals (`Total_titles`, `Total Movies`, `Total Tv Show`, `Total Country`, `total Genres`, `Avg Movie Duration`, `Content_Added`, `titles by genre`, `Titles by Country`).

![Power BI Data Model](modeling.png)

---

## Dashboard Pages

All pages share a consistent navigation sidebar, interactive slicers (**Type**, **Genres**, **Year**), and a **Reset** button to clear active filters.

### 1. Netflix Content Overview (`1_overview_page.png`)
Provides an executive summary of the catalog with 6 KPI cards and core breakdowns:
- **Movies and TV Show Distribution** (Donut chart)
- **Top 5 Genres** (Horizontal bar chart)
- **Count of Titles by Rating Category** (Column chart)
- **Content Added by Year** (`2015–2025` line trend)
- **Count of Titles by Director** (Column chart)

![Netflix Content Overview](1_overview_page.png)

### 2. Genre & Content Strategy (`2_Genre_page.png`)
Focuses on how Movies and TV Shows are distributed across all 16 genres and over time:
- **Titles by Genre and Type** (Clustered column chart comparing Movies vs. TV Shows per genre)
- **Total Titles by Release Year and Type** (`1990–2025` area chart)
- **Genre Distribution** (Donut chart showing share across all 16 `listed_in` genres)

![Genre & Content Strategy](2_Genre_page.png)

### 3. Country & Strategy (`3country_page.png`)
Highlights geographic representation and format mix by country:
- **Titles by Country** (Sorted column chart across countries)
- **Titles by Country and Type** (Clustered bar chart showing Movie vs. TV Show counts per country)
- **Country-wise Distribution** (Donut chart showing catalog share by country)

![Country & Strategy](3country_page.png)

---

## How to Open & Use

1. Download or clone this folder.
2. Open **`netflix.pbix`** in **Microsoft Power BI Desktop**.
3. *(Optional)* If prompted to refresh data paths, point the data source in **Transform data → Data source settings** to your local copy of **`Netflix_Analytics.xlsx`**.
4. Use the left navigation buttons to switch between the three report pages, and use the **Type**, **Genres**, **Year**, and **Reset** controls to filter interactively.
