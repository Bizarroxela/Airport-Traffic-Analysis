# ✈️ Airport Complaint Analysis

**Exploratory analysis and geospatial visualization of airline passenger complaints by airport, category, and time — identifying patterns in complaint volume across domestic and international hubs.**

> DSC 640 — Data Visualization | Bellevue University | By Matthew Rice

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Analysis and Visualizations](#analysis-and-visualizations)
- [Key Findings](#key-findings)
- [Repository Structure](#repository-structure)
- [Requirements](#requirements)
- [How to Run](#how-to-run)
- [Author](#author)

---

## Project Overview

This project analyzes passenger complaint data across airports worldwide, combining a complaints-by-subcategory dataset with IATA/ICAO airport coordinates to produce both standard statistical charts and interactive geospatial visualizations. The goal is to surface patterns in complaint volume by complaint category, airport size, and time period — providing insight into where service failures are most concentrated and how complaint trends have shifted over time.

**Questions explored:**
- Which complaint categories account for the highest volume of passenger grievances?
- Which airports generate the most complaints, and how does complaint volume scale with airport size?
- How has the overall volume of complaints trended over time?
- Are major hub airports disproportionately represented in complaint data?

---

## Dataset

### Sources

| File | Description |
|---|---|
| `complaints-by-subcategory.csv` | Passenger complaint records by airport (IATA code), category, subcategory, and month |
| `iata-icao.csv` | Airport reference table mapping IATA codes to latitude/longitude coordinates |

The two datasets are merged on IATA airport code to produce a geocoded complaints table used for mapping.

### Key Fields

| Field | Description |
|---|---|
| `airport` | IATA airport code (e.g., ATL, LAX, ORD) |
| `category` | High-level complaint category |
| `year_month` | Month of complaint record (datetime) |
| `count` | Number of complaints for that airport/category/month combination |
| `latitude` / `longitude` | Airport coordinates (joined from IATA reference table) |
| `hub_size` | Quartile-based airport size tier (Small / Medium / Large / Major Hub) |

---

## Analysis and Visualizations

The notebook produces six visualizations:

| Chart | Type | Description |
|---|---|---|
| **Complaint Counts by Category** | Horizontal bar chart | Ranked total complaints across all airports by complaint category |
| **Global Complaints Heatmap** | Interactive Folium heatmap | Geographic density of complaints weighted by total volume per airport |
| **Complaints by Airport (Bubble Map)** | Interactive Plotly scatter-geo | Bubble size and color both encode total complaint volume per airport on a world map |
| **Distribution of Complaints per Airport** | Box plot | Spread and outliers of per-airport complaint totals, revealing heavy right skew |
| **Trend in Complaints Over Time** | Line chart | Monthly total complaint volume across all airports over the full date range |
| **Complaints by Hub Size** | Grouped box plot | Complaint volume distribution segmented by airport size tier (Small → Major Hub) |

The interactive heatmap is saved as `complaints_heatmap.html` and can be opened in any browser. The remaining charts are exported as high-resolution PNG files.

---

## Key Findings

- **Major hub airports experience significantly higher complaint volumes** — the quartile-based hub size analysis confirms a clear step-up in both median and spread of complaints as airport size increases.
- **Complaint distribution is heavily right-skewed** — a small number of large airports account for a disproportionate share of total complaints, visible in both the box plot and bubble map.
- **Complaint categories are not evenly distributed** — certain categories dominate total volume, suggesting systemic service issues in specific areas of the passenger experience.
- **Temporal trends are visible** — the complaints-over-time line chart reveals fluctuations in monthly volume that may correspond to seasonal travel patterns or industry-wide events.

---

## Repository Structure

```
Airport-Traffic-Analysis/
│
├── notebooks/
│   └── DSC640_MatthewRice_week10.ipynb    # Full analysis pipeline and visualizations
│
└── README.md
```

> **Note:** The source CSV files (`complaints-by-subcategory.csv`, `iata-icao.csv`) and output files (`complaints_heatmap.html`, PNG exports) are not included in this repository. Update the local file paths in the notebook before running. See [How to Run](#how-to-run) below.

---

## Requirements

```
pandas
matplotlib
seaborn
folium
plotly
kaleido
```

Install all dependencies:
```bash
pip install pandas matplotlib seaborn folium plotly kaleido
```

> `kaleido` is required by Plotly to export static PNG images via `fig.write_image()`.

---

## How to Run

1. Clone the repository:
```bash
git clone https://github.com/Bizarroxela/Airport-Traffic-Analysis.git
cd Airport-Traffic-Analysis
```

2. Place your source CSV files in a local directory and update the paths at the top of the notebook:
```python
complaints = pd.read_csv("/your/path/complaints-by-subcategory.csv")
iata = pd.read_csv("/your/path/iata-icao.csv")
```

3. Update any output paths for saved figures:
```python
plt.savefig("/your/path/complaints_by_category.png", dpi=300, bbox_inches="tight")
```

4. Launch the notebook:
```bash
jupyter notebook notebooks/DSC640_MatthewRice_week10.ipynb
```

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Bizarroxela/Airport-Traffic-Analysis/blob/main/notebooks/DSC640_MatthewRice_week10.ipynb)

---

## Author

**Matthew Rice** — [@Bizarroxela](https://github.com/Bizarroxela)

*Part of an applied data science portfolio covering data visualization, sports analytics, healthcare analytics, and machine learning.*
