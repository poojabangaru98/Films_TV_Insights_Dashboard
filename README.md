# Films & TV Content Insights Dashboard

## Project Overview
This project presents an end-to-end media analytics case study using Power BI to evaluate **audience engagement drivers**, **content volume distribution**, and **runtime optimization sweet spots** across a streaming catalog.  
The analysis focuses on transforming flat raw metadata into a dynamic, executive-ready semantic model adhering to modern UI/UX and data normalization standards.

---

## Problem Statement
Streaming platforms navigate highly saturated content landscapes where production volume must be balanced carefully against viewer satisfaction.  
This project aims to answer key operational and catalog performance questions such as:
- Which individual content profiles and specific age certifications generate the highest user footprint?
- Is there an optimal runtime threshold where audience engagement spikes across different formats?
- How does historical content volume distribution shift when comparing standalone features versus long-form series?

The objective is to support **data-driven catalog curation and licensing strategies**.

---

## Dashboard Previews

### 🎬 Movie Content View
When filtered for **Movies**, the dashboard focuses heavily on feature-length distributions, capturing major historic peaks and showing *Inception* as the top-performing title by engagement.

![Movie Analytics View](reports/dashboard_movies.png)

### 📺 TV Show Content View
When toggled to **Shows**, the interface shifts dynamically to track episodic runtimes and volume scales, automatically identifying *Breaking Bad* as the leading series.

![TV Show Analytics View](reports/dashboard_shows.png)

---

## Dataset Deep Dive & Understanding

Before constructing the semantic model, a thorough data exploration phase was conducted to scrutinize the fields, understand distribution patterns, and handle structural anomalies across the **5,283 records** containing both movies and shows.

### Field-Level Analysis & Data Logic:

* **`id` (Unique Identifier):** Serves as the primary key for distinct entities. A unique count (`DISTINCTCOUNT`) of this field is utilized to calculate dynamic operational volume trends (e.g., total asset footprint per release year).
* **`title` (Content Nomenclature):** Contains recognizable global media titles, forming the core descriptive attribute for granular visualization.
* **`type` (Classification Category):** Divided strictly into two operational segments: `MOVIE` and `SHOW`. This field forms the primary categorical axis for dashboard filtering.
* **`release_year` (Temporal Distribution):** Spans a historical timeline from 1953 to 2022. Structural exploration reveals that this timeline contains non-contiguous data with missing historical periods (e.g., 1955, 1957), which was accounted for during trend line generation.
* **`runtime` (Duration Metric):** Represented as a continuous numeric value in minutes. Data distribution was evaluated to establish duration ranges, monitor extreme outliers, and map optimal viewer engagement intervals.
* **`age_certification` (Demographic Classification):** Contains notable data gaps where classification tags are blank. Because external imputation lacks a reliable surrogate logic, missing values are intentionally left as `(Blank)` within the model to maintain reporting integrity.
* **`imdb_score` & `imdb_votes` (Performance & Volume):** `imdb_score` represents direct user sentiment, while `imdb_votes` measures the total voting population footprint. To address the inherent subjectivity of high scores backed by low voting volume, these two fields were engineered into a weighted metric to prevent skewed analysis.
* **`description` (Textual Metadata):** Unstructured text strings describing content plots. While excluded from the primary operational dashboard metrics, this field provides high-potential raw text suitable for downstream keyword extractions and genre classification workflows.

----

## Project Structure

```text
Films_TV_Insights_PowerBI/
├── README.md
│
├── reports/
│   ├── dashboard_movies.png
│   └── dashboard_shows.png
│
├── dataset/
│   └── Netflix TV Shows and Movies.xlsx
│
└── Film_TV_Insights.pbix

```

---

## Analysis Sections

### 1. Audience Engagement & Metric Weighting
Focuses on evaluating title-level performance by neutralizing the inherent statistical bias of high-rated but low-volume niche media entries.

- **Technical Implementation:** Engineered a weighted engagement index (IMDb Score × Votes) to isolate accurate audience footprints.
- **Visual Presentation:** Implemented custom Top N filters mapped to localized cards to automatically expose peak performers relative to any active filter state.

---

### 2. Runtime Sweet-Spot Distributions
Investigates the relationship between content length and performance to discover structural trends.

- **Technical Implementation:** Dynamic scatter plot layouts mapped against runtimes.
- **Visual Presentation:** Multi-variable trend mapping showing tight user engagement clusters between 1.5–2.0 hours for feature films and 45–60 minutes for episodic series.

---

### 3. Classification & Demographics Mix
Tracks catalog volume profiles to understand structural category targeting over the last few decades.

- **Technical Implementation:** Categorical volume breakdowns restricted to modern distribution eras.
- **Visual Presentation:** Proportional volume matrices highlighting the market volume dominance of specific certification classes (e.g., TV-14 ratings).

---

## Key Findings
- User engagement indices reveal highly concentrated focus zones, identifying distinct "sweet spots" for maximum retention.
- Catalog volume distributions are heavily skewed toward specific age tiers, which dictate the platform's broader content strategy.
- High average scores do not necessarily imply market volume depth; volume metrics and engagement weightings must be balanced to assess true asset value.

---

## How to Download & Run the Interactive Dashboard
To interact with the dynamic slicers, follow these instructions:

1. Download the Film_TV_Insights.pbix application file from the repository root.
2. Ensure you have the free Microsoft Power BI Desktop client installed locally.
3. Open the file to view relationships, cross-filter charts dynamically, and explore the backend data model configurations.

---

## Tools & Skills Used
* **BI Tool:** Power BI Desktop
* **Data Modeling Techniques:** Custom DAX/Calculated Fields, Cross-Filtering Slicers, Top N Matrix Rules.
* **UI/UX Best Practices:** Structured container grids, modern card drop shadows, clean single-accent hierarchy, and minimal axis label redundancies.


---

## Author

**Pooja Bangaru**  
Data Analyst / Business Analyst  
📧 Email: poojabangaru98@gmail.com  
🔗 LinkedIn: https://www.linkedin.com/in/pooja-bangaru/