# MidtermProject — COVID-19 Exploratory Data Analysis

**A multi-region visual analysis of COVID-19 outcomes across the United States, Europe, and Asia using real-world epidemiological data.**

---

## Overview

This project performs exploratory data analysis (EDA) on global COVID-19 data sourced from the **COVID-19 Data Hub** (Guidotti & Ardia, 2020). Using seven visualizations, it examines how the pandemic unfolded differently across U.S. states, heavily affected nations, and regions in Europe and Asia — exploring deaths, testing rates, vaccination coverage, ICU strain, and government policy responses.

The analysis spans U.S. state-level data, country-level comparisons among the five hardest-hit nations, and regional deep-dives into European ICU capacity and Asian testing policy.

---

## Visualizations & Findings

### Plot 1 — COVID-19 Deaths in Top 6 U.S. States (Faceted Line Plot)
Tracks cumulative COVID-19 deaths over time (2020–2024) for the six states with the highest total death counts: California, Florida, Michigan, New York, Pennsylvania, and Texas. Each panel uses a free y-axis to better reflect the scale unique to each state. The plots reveal distinct wave patterns — sharp surges in late 2020/early 2021 and again in winter 2021/2022 — with New York showing an especially steep early spike reflective of its initial outbreak severity.

**Data:** `covid19(country = "United States", level = 2)`

---

### Plot 2 — Stringency Index vs. Confirmed Cases (Bubble Scatter Plot)
Plots each U.S. state's stringency index (a measure of government restriction intensity) against its total confirmed cases per 100,000 people as of December 31, 2021. Bubble size encodes population in millions. The chart probes whether stricter policy measures correlated with lower case counts — with mixed results, reflecting the complexity of confounding factors like population density, compliance, and timing of interventions.

**Data:** `covid19(country = "United States", level = 2)` filtered to 2021-12-31

---

### Plot 3 — Top 10 U.S. States by COVID-19 Testing Per Capita (Horizontal Bar Chart)
Ranks the ten states with the highest cumulative tests per person using a horizontal bar chart for readability. The District of Columbia and Rhode Island lead significantly, likely due to their small geographic size and concentrated urban infrastructure enabling high testing throughput. The chart highlights stark disparities in testing investment and capacity across states.

**Data:** `covid19(country = "United States", level = 2)`

---

### Plot 4 — COVID-19 Deaths Per 100k by Country (Density Plot)
Compares the distribution of deaths per 100,000 people over time for five countries with notably severe COVID-19 outcomes: Peru, Brazil, the United States, the United Kingdom, and Italy. Peru shows a dramatically right-skewed distribution with a high-density peak, reflecting its exceptionally high per-capita death toll. The U.S. and Italy show broader, more spread-out distributions, while Brazil and the UK sit between extremes.

**Data:** `covid19(countries = c("Peru","Brazil","United States","United Kingdom","Italy"), level = 1)`

---

### Plot 5 — COVID-19 Vaccination Rates by U.S. State (Choropleth Map)
A geospatial map shading each state by its most recent vaccination rate (light blue = lower, dark green = higher). Northeastern states and the West Coast generally show higher vaccination coverage, while several Southern and Mountain West states lag behind. The map is constructed by joining COVID-19 Hub vaccination data with R's built-in `map_data("state")` coordinates.

**Data:** `covid19(country = "United States", level = 2)` — latest date per state

---

### Plot 6 — ICU Patients in European Countries (Box Plot)
Displays the distribution of ICU patient counts across Germany (DEU), France (FRA), Italy (ITA), Spain (ESP), and Switzerland (CHE) over the course of the pandemic. Italy and France show the widest distributions and highest median ICU loads, reflecting the severe hospital strain they experienced during major waves. Switzerland shows a comparatively compressed distribution, consistent with its smaller population and well-resourced healthcare system.

**Data:** `covid19()` filtered to ISO codes DEU, FRA, ITA, ESP, CHE

---

### Plot 7 — Testing Policy Distribution in Asian Countries (Violin Plot)
Visualizes the spread and density of government testing policy scores (a categorical policy stringency metric) for Japan (JPN), China (CHN), Taiwan (TWN), South Korea (KOR), and India (IND). South Korea and Japan show tighter distributions concentrated at higher policy levels, reflecting their well-documented early adoption of aggressive, organized testing regimes. China's distribution is notably different in shape, reflecting policy shifts over time.

**Data:** `covid19()` filtered to ISO codes JPN, CHN, TWN, KOR, IND

---

## Key Takeaways

COVID-19 outcomes varied dramatically by geography, policy response, and healthcare infrastructure. In the U.S., a small set of high-population states accounted for the bulk of deaths, while testing capacity was unevenly distributed and not clearly tied to restriction stringency. Internationally, Peru stands out for its disproportionately high per-capita death toll. European nations like Italy and France faced severe ICU strain during peak waves, while Asian countries such as South Korea and Japan maintained more consistent testing policy frameworks throughout the pandemic. Together, these visualizations illustrate that no single factor — policy stringency, testing volume, or vaccination rate — fully explains outcomes in isolation.

---

## Libraries & Tools

- **Language:** R (R Markdown)
- **Visualization:** `ggplot2`, `ggthemes`
- **Data Wrangling:** `dplyr`, `tidyverse`
- **COVID Data:** `COVID19` (COVID-19 Data Hub)
- **Mapping:** `maps`
- **Additional:** `viridis`, `pheatmap`

---

## Data Source

All COVID-19 data is sourced from the **COVID-19 Data Hub**:

> Guidotti, E., Ardia, D. (2020). "COVID-19 Data Hub." *Journal of Open Source Software*, 5(51):2376. doi: 10.21105/joss.02376

> Guidotti, E. (2022). "A worldwide epidemiological database for COVID-19 at fine-grained spatial resolution." *Scientific Data*, 9(1):112. doi: 10.1038/s41597-022-01245-1
