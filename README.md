# Google Play Store App Insights Analysis

Analysis of 9,600+ Google Play Store apps to find what drives an app's success: ratings, installs, pricing and user engagement. The results are presented as interactive dashboards in **Tableau** and **Power BI**.

<p align="center">
  <img src="Tableau Dashboard.png" alt="Google Play store App Insights Tableau Dashboard" width="1000">
</p>


## Business problem

A mobile app company wants to know:

- Which factors contribute to an app's success on the Google Play Store?
- Which categories have the most demand and the highest ratings?
- How do app size, price and type (free or paid) affect ratings, reviews and installs?

## Dataset

- **Source:** [Google Play Store Apps – Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps)
- **Size:** 10,357 rows × 13 columns (snapshot from August 2018)
- **Columns:** App, Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres, Last Updated, Current Ver, Android Ver

## Tools used

| Tool | Used for |
| --- | --- |
| Tableau Public | Data cleaning (calculated fields, LOD expressions), analysis sheets, interactive dashboard |
| Power BI | Interactive dashboard with KPI cards and slicers |
| Excel | First look at the raw data |

## Data cleaning

| Issue | Fix |
| --- | --- |
| 698 duplicate app rows | Kept one row per app (the row with the most reviews) using `{FIXED [App] : MAX([Reviews])}` |
| 1,465 missing ratings | Left blank so they don't pull the average down; excluded from rating charts |
| 1,526 missing sizes ("Varies with device") | Grouped as a separate size band |
| 1 missing Type | Removed |
| Price stored as text ("$4.99") | Converted to a number |
| Last Updated stored as text | Converted to a date |
| Multiple genres in one cell ("Puzzle;Brain Games") | Split out the primary genre |
| Broken characters in app names | Cleaned with REPLACE |

**Result:** 9,637 unique apps across 33 categories.

## KPIs

| KPI | Value |
| --- | --- |
| Total apps | 9,637 |
| Average rating | 4.17 / 5 |
| Categories | 33 |
| Total installs | 75,000M+ |
| Apps updated in 2018 | 6,271 |

## Key insights

1. **The market is free:** 92% of apps are free (8,900+ free vs 750+ paid). Free apps also get far more reviews per app.
2. **Demand is concentrated:** Game (13,400M+ installs), Communication (11,000M+) and Tools (8,000M+) lead total installs.
3. **The top-rated categories are niche:** Events, Art & Design and Education have the highest average ratings.
4. **Popularity ≠ quality:** the correlation between installs and rating is close to zero (0.04).
5. **Most apps are small:** the largest group of apps is under 10 MB.
6. **Broad audience:** about 82% of apps are rated "Everyone".
7. **Apps are kept fresh:** about 65% of apps were updated in 2018.

## Recommendations

- Launch free and earn through in-app purchases or ads, not upfront pricing.
- Target high-demand categories (Game, Tools, Productivity) for scale, or high-rated niches (Education, Art & Design) for an easier rating win.
- Plan regular updates and track ratings after each release.
- Keep app size small where possible.
- Design for the "Everyone" audience by default.

## Dashboards

**Tableau:** [View on Tableau Public](ADD-TABLEAU-PUBLIC-LINK)

**Power BI:** see the `.pbix` file in this repo.

![Power BI dashboard](images/powerbi_dashboard.png)

Both dashboards include KPI cards, top categories by installs, top apps, the free vs paid split, content rating mix and the app size distribution, with filters for Category, Type and Content Rating.

## Repository structure

```
├── data/
│   └── googleplaystore.xlsx
├── tableau/
│   └── App_Insights.twbx
├── powerbi/
│   └── App_Insights.pbix
├── images/
│   ├── tableau_dashboard.png
│   └── powerbi_dashboard.png
└── README.md
```

## Limitations

- Installs are lower bounds ("1,000,000+"), not exact counts.
- The data has one update date per app, so update frequency can't be measured directly.
- The data is a 2018 snapshot.

## Author

**Rakshit Raikar**, Data Analyst
[LinkedIn](https://linkedin.com/in/rakshit-raikar-r) · [GitHub](https://github.com/Rakshit-Raikar)
