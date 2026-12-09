# Data Visualization

**Student Name:** Talha Abdullah Bangyal  
**Course:** Data Visualization
**Roll Number:** SU92-BAIFM-F25-002
**Section:** BS(AI)-7C
**Department:** Software Engineering

## Assignment 1

Assignment 1 is implemented as five Jupyter notebooks. Each notebook contains the data preparation, charts, and written interpretation required by `Assignment 1/TASKS.md`.

| Notebook | Topic |
| --- | --- |
| `task1.ipynb` | Summary statistics and the Datasaurus datasets |
| `task2.ipynb` | Life-expectancy trends and the spaghetti problem |
| `task3.ipynb` | Penguin distributions, relationships, and Simpson's paradox |
| `task4.ipynb` | Choosing charts for the `mpg` dataset |
| `task5.ipynb` | Airline passenger trends and seasonality |

### Run the assignments

Install the notebook dependencies:

```bash
pip install pandas numpy matplotlib jupyter ipykernel
```

Open a notebook from the Assignment 1 directory so its relative `data/` path resolves correctly:

```bash
cd "Assignment 1"
jupyter notebook
```

The assignment datasets are already included in `Assignment 1/data/`. To download fresh copies, run:

```bash
python download_assignment_data.py
```

## Assignment 2

Assignment 2 applies principles of visual perception and cognitive processing to five fully executed Jupyter notebooks in `Assignment 2/`.

| Notebook | Topic | Data | Key Concepts & Findings |
| --- | --- | --- | --- |
| `task1.ipynb` | Preattentive attributes and visual search | `stimuli_search.csv` | Renders colour, shape, and conjunction search trials, measures observer response times, compares search slopes against set size, and explains accidental conjunctions. |
| `task2.ipynb` | Gestalt principles of grouping | `stimuli_gestalt.csv`, `tips.csv` | Demonstrates Proximity, Similarity, Enclosure, Continuity, Closure, and Connection; records observer grouping responses; and applies proximity to grouped bar charts. |
| `task3.ipynb` | Cognitive load and the data-ink ratio | `car_crashes.csv`, `tips.csv` | Classifies intrinsic, extraneous, and germane load; calculates data-ink; progressively declutters an overloaded chart; applies regional chunking; and shows when additional reference ink reduces cognitive load. |
| `task4.ipynb` | Channel effectiveness, measured | `channel_trials.csv`, `iris.csv` | Compares Position, Length, Angle, Area, and Colour through observer trials, ranks channels by mean absolute error, and applies the results to an Iris petal-length chart. |
| `task5.ipynb` | Redesigning for the human visual system | `gapminder.csv` | Audits a 142-country spaghetti chart, redesigns it around Rwanda's 1994 life-expectancy collapse and recovery, tests the message with an observer, and exports `perception_redesign.png`. |

### Run Assignment 2

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn jupyter ipykernel
```

Open a notebook from the `Assignment 2` directory so relative `data/` paths resolve correctly:

```bash
cd "Assignment 2"
jupyter notebook
```

Datasets and generated stimuli files (`SEED = 42`) are located in `Assignment 2/data/`. To re-download or regenerate fresh copies, run:

```bash
python download_assignment_data.py
```

Generated outputs include:
- `search_results.csv`: Empirical reaction times from 18 search trials.
- `channel_results.csv`: Empirical ratio estimates and absolute error across 30 perceptual channel trials.
- `perception_redesign.png`: 300 DPI publication-grade figure of the Gapminder life expectancy redesign.

## Assignment 3

Assignment 3 is implemented as five separate Jupyter notebooks that follow
the Week 3 Matplotlib and Seaborn brief in `Assignment 3/TASKS.md`. The
notebooks rebuild misleading charts, compute visual audits, test accessible
colour palettes, produce a clinical review figure, and document the design
decisions and data-cleaning rules.

| Notebook | Topic | Data | Key Concepts & Findings |
| --- | --- | --- | --- |
| `task1.ipynb` | Rebuilding and diagnosing nine charts | `case01`–`case07`, `vitals_10k.csv` | Rebuilds the published recipes, checks their self-check values, identifies the actual mechanism behind each misleading claim, and plots honest redesigns. |
| `task2.ipynb` | Lie Factor audit | `case07_lie_factor.csv`, `case07_dual_axis_series.csv` | Computes Tufte's Lie Factor with `vizlib.lie_factor()`, identifies exaggerated and understated graphics, handles area encodings, and explains why a dual-axis chart has no single Lie Factor. |
| `task3.ipynb` | Colour-vision deficiency and palette safety | Course palette and a Matplotlib palette | Creates normal-vision and CVD simulation swatches, measures the closest colour pair with OKLab ΔE, and states when direct labels or a second visual channel are required. |
| `task4.ipynb` | Clinical review figure | `vitals_10k.csv` | Cleans ward names and mixed date formats, records BMI and heart-rate data-quality issues, and exports a 300 DPI 2×2 figure with a histogram, ward box plot, scatter plot, and signed correlation heatmap. |
| `task5.ipynb` | Written justification | `partD_figure.png` from Task 4 | Provides the one-page justification for chart choices, visual channels, declared parameters, exclusions, and the ethics rule for removing device-fault readings. |
| `task6.ipynb` | Bonus: Preattentive pop-out experiment | Synthetic 12×18 digit grid (`SEED = 1947`) | Builds 4 pop-out panels (none, colour, size, enclosure ring) and charts 5-reader search times. |

The `Assignment 3` folder contains the shared toolkit (`vizlib.py`) and all ten bundled synthetic datasets. To open the notebooks:

```bash
cd "Assignment 3"
jupyter notebook
```

The data checker is named for consistency with the earlier assignments. The
Week 3 data is already included in `Assignment 3/data/`, so the script
validates that all ten required datasets are present rather than downloading
them from the internet. Install the notebook dependencies if needed:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter ipykernel
```

Task 4 produces `partD_figure.png` when executed. Task 1 and Task 3 also
produce the saved chart and palette-analysis figures described in their
notebooks.

## Assignment 4

Assignment 4 covers **Week 4 — Time-Series, Proportions & Hierarchies** in `Assignment 4/`:

| Notebook | Topic | Data |
| --- | --- | --- |
| `task1.ipynb` | Rebuild & diagnose 9 upstream-broken charts (Parts A) | `case01`–`case09` |
| `task2.ipynb` | Window reports, smoothers, seasonal decomposition & lag (Part B) | `sessions_hourly.csv` |
| `task3.ipynb` | Part-to-whole legality & reader ranking experiment (Part C) | `shares_eight.csv`, `case08`, `case09` |
| `task4.ipynb` | 2×2 e-commerce review figure exported at 300 DPI (Part D) | `sessions_hourly.csv`, `revenue_catalogue.csv` |
| `task5.ipynb` | Written justification & window ethics clause (Part E) | `partD_figure.png` |
| `task6.ipynb` | Bonus: `flights.csv` banked 45°, cycle plot & additive vs multiplicative residuals (Part F) | `../Assignment 1/data/flights.csv` |

## Assignment 5

Assignment 5 covers **Week 5 — Multivariate Data & Geospatial Visualization** in `Assignment 5/`:

| Notebook | Topic | Data |
| --- | --- | --- |
| `task1.ipynb` | Rebuild & diagnose 9 encoding/geography charts (Part A) | `health_indicators.csv`, `district_health.csv`, `districts.geojson`, `case05`, `smallarea_cases.csv`, `region_profiles.csv` |
| `task2.ipynb` | Size range, overplotting, scaling/PCA, projection & Poisson funnel (Part B) | `health_indicators.csv`, `scatter_dense.csv`, `districts.geojson`, `smallarea_cases.csv` |
| `task3.ipynb` | Two-map reader activity (`partC_reader_results.csv`) (Part C) | `county_crime.csv`, `districts.geojson` |
| `task4.ipynb` | 4-variable bubble, rank-scaled PCP & normalized choropleth (Part D) | `health_indicators.csv`, `district_health.csv`, `districts.geojson` |
| `task5.ipynb` | Written justification & counterfactual (Part E) | `partD1`–`partD3` |
| `task6.ipynb` | Bonus: Normalized density map Jenks vs Quantile (Part F) | `district_health.csv`, `districts.geojson` |

## Assignment 6

Assignment 6 covers **Week 6 — Class Task: National Grid Integration Checkpoint** in `Assignment 6/`:

| Notebook | Topic | Data |
| --- | --- | --- |
| `task1.ipynb` | Audit, clean 11 defects, write `clean/` & decisions table (Task A) | `district_grid.csv`, `grid_daily.csv`, `generation_mix.csv`, `regions.geojson` |
| `task2.ipynb` | Three exploratory charts on energy, solar & reliability (Task B) | `clean/*.csv` |
| `task3.ipynb` | Normalized board figure (`partC_board_figure.png`) & counterfactual (Task C) | `clean/*.csv`, `regions.geojson` |
| `task4.ipynb` | Bonus: Interactive `LinkedBrush` on district reliability (Task D) | `clean/district_grid_clean.csv` |

## Assignment 7

Assignment 7 covers **Week 7 — The Dashboard: Federal Transit Authority** in `Assignment 7/`:

| Notebook | Topic | Data |
| --- | --- | --- |
| `task1.ipynb` | Audit & clean 14 defects across 4 files, write `clean/` & decisions table (Task A) | `district_transit.csv`, `routes.csv`, `ridership_daily.csv`, `fare_revenue.csv`, `regions.geojson` |
| `task2.ipynb` | Static 2×2 spine & `rate_decomposition` Simpson's reversal (Task B) | `clean/*.csv` |
| `task3.ipynb` | Plain-Matplotlib `LinkedBrush` + double-counting contract (Task C) | `clean/routes_clean.csv` |
| `task4.ipynb` | One-screen board dashboard (`partD_dashboard.png`) with zero channel conflicts (Task D) | `clean/*.csv`, `regions.geojson` |
| `task5.ipynb` | Methodology, counterfactual & ethics note (Task E) | `partD_dashboard.png` |
| `task6.ipynb` | Bonus: Five-reader 30-second dashboard audit (`partF_dashboard_audit.csv`) (Task F) | `partD_dashboard.png` |

## Assignment 8

Assignment 8 covers **Week 8 — The Wide File: Preprocessing, EDA & PCA** in `Assignment 8/`:

| Notebook | Topic | Data |
| --- | --- | --- |
| `task1.ipynb` | Audit & clean 20 defects across 48 columns, write `clean/` & decisions table (Task A) | `screening_panel.csv`, `lab_batches.csv`, `district_health.csv`, `regions.geojson` |
| `task2.ipynb` | Statistics table, MNAR missingness & HbA1c imputation priced (Task B) | `clean/screening_panel_clean.csv` |
| `task3.ipynb` | 4 exploratory figures & Simpson's `activity_score` vs cholesterol reversal (Task C) | `clean/screening_panel_clean.csv` |
| `task4.ipynb` | `pca_five.csv` check, scale sensitivity & standardised PCA (`partD_pca.png`) (Task D) | `pca_five.csv`, `clean/screening_panel_clean.csv` |
| `task5.ipynb` | After-outcome (`meds_dispensed`) & selection-before-CV leakage audit (Task E) | `clean/screening_panel_clean.csv` |
| `task6.ipynb` | Bonus: Selection-before-CV leak curve across `k = 2..80` (Task F) | `clean/screening_panel_clean.csv` |
