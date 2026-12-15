# Kansas City 311: Forecasting Request Volume, Plus a Power BI Dashboard

**Question:** How many 311 requests should Kansas City expect over the coming weeks, what are residents asking for, and how quickly does the city resolve different kinds of requests?

## Summary

I analyzed about 857,000 requests from Kansas City's 311 system (February 2021 to November 2026), built a weekly volume forecast, and built a four-page Power BI dashboard.

- A ridge regression using recent volume, last year's seasonal level, and holiday flags missed weekly volume by 8% to 11% over a held-out year (1 to 8 weeks ahead). The same-week-in-prior-years baseline missed by 13.6%, and "assume it stays at the last known week" missed by 10.8% to 17.9%.
- The forecast was saved before the weeks it covers, so it can be graded in public. Early results are below, including one clear miss.
- Request labels in the city's data changed repeatedly over time. I grouped requests by department so the series stays consistent.

## Dashboard

The Power BI file is in `dashboard/kc-311-dashboard.pbix`. It loads the aggregate tables in `outputs/`.

**Overview:** weekly volume, the last four weeks against the same weeks last year, and seasonality by month.
![Overview](outputs/figures/dashboard_overview.png)

**Forecast:** actual volume against two forecast versions, with a table that marks each week as inside or outside the likely range.
![Forecast](outputs/figures/dashboard_forecast.png)

**Requests:** what residents ask for, and how requests are submitted (phone, mobile app, web form).
![Requests](outputsfigures/dashboard_requests.png)

**Where and how fast:** requests by council district and how quickly each type of work gets resolved.
![Where and how fast](outputs/figures/dashboard_where_how_fast.png)

## Data

- **Source:** City of Kansas City, Missouri, Open Data KC (data.kcmo.org), [311 Call Center Reported Issues]
- **Downloaded:** 2026-11-24 (used for the model) and 2026-12-09 (used for the dashboard and for grading; this file runs through 2026-12-07)
- **Size:** about 857,000 rows and 18 columns in the first download
- **Privacy:** address, latitude/longitude, and free-text columns are never loaded into the analysis or the dashboard. Everything committed here is aggregate counts and durations by group. The raw data is not in this repo.

> [Any user of this website providing any software application, or other secondary or derivative application using data supplied at this website shall do the following: Include the following disclaimer at the site where the software application, or other secondary or derivative application can be accessed or downloaded:

“This site provides applications using data that has been modified for use from its original source, www.data.kcmo.gov, the official open data website of the City of Kansas City. The City of Kansas City makes no claims as to the content, accuracy, timeliness, or completeness of any of the data provided at this site. The data provided at this site is subject to change at any time. It is understood that the data provided at this site is being used at one’s own risk.”

Comply with any additional Terms of Use set forth by the City agency or department providing data used by the software application, or other secondary or derivative application, including, without limitation, requirements to include additional citations or disclaimers at the site where the application can be accessed or downloaded., copied exactly from the "Use of Data" section at https://data.kcmo.org/terms]

Data courtesy of the City of Kansas City, Missouri.

## What I did

1. **Explored and cleaned the data.** Status labels were inconsistent in capitalization. Issue-type labels changed over time: "animal services" appears in June 2025, "a pothole" in December 2023, and the sewer and cart-program labels were renamed or split out. I grouped requests by department work group into families (solid waste, streets and public works, neighborhood and property, water and sewer, parks and trees, and others).
2. **Defined a consistent series.** "Core" requests are every family except animal services (new in the system in mid-2025) and snow (event-driven). Training starts in January 2022 to skip the launch ramp.
3. **Flagged event weeks** (December 26 2022, July 17 2023, January 22 and 29 2024). They are left out of training and scoring, because past volume can't predict them.
4. **Built baselines first**, then ridge regression and gradient boosting, forecasting 1, 4, and 8 weeks ahead with rolling retraining every 13 weeks.
5. **Sized the forecast ranges on one year and tested them on another** so the coverage numbers are out-of-sample.
6. **Aggregated the data in Python** and built the dashboard in Power BI.

## Results

Held-out year: November 24, 2025 to November 16, 2026. Numbers are the average miss as a percentage of weekly volume (lower is better).

| Model | 1 week ahead | 4 weeks ahead | 8 weeks ahead |
|---|---|---|---|
| Ridge v2 (holiday-specific flags) | 8.2 | 9.5 | 10.6 |
| Ridge v1 | 8.7 | 9.9 | 10.8 |
| Gradient boosting | 11.4 | 11.5 | 12.9 |
| Last observed value | 10.8 | 13.1 | 17.9 |
| Same week, 2 prior years | 13.6 | 13.6 | 13.6 |

The simpler model beat gradient boosting, which is plausible with only about 250 weekly data points.

The forecast comes with a "likely range." Sized on the previous year and checked on the held-out year, it contained the actual value in 81% to 96% of weeks (v1) and 85% to 94% (v2), depending on the horizon. With about 52 weeks per horizon, those coverage numbers are rough.

![Forecast](figures/forecast_next_8_weeks.png)

## Forecast check (v1 and v2)

I downloaded the Kansas City 311 data on 2026-11-24 and trained the model only on data through the week of 2026-11-16. It forecasts core request volume for the 8 weeks starting 2026-11-23 through the week of 2027-01-11. I saved the forecast unchanged in `outputs/` and committed it on 2026-12-09. Some of those weeks had already passed by then, so the cleanest forward test is the weeks that start after the commit date. The earlier weeks were still unseen by the model, but they were already over.

**v1** is the original model, with a single "holiday count" input. **v2** adds separate flags for Thanksgiving, Christmas, and New Year's weeks. I built v2 after seeing v1 miss Thanksgiving week, so Thanksgiving week is not a fair test of v2. Both versions were committed on 2026-12-09, before the weeks starting December 14.

Early look at the two weeks that had finished when I downloaded the second file:

| Week starting | Actual | v1 forecast (range) | v2 forecast (range) |
|---|---|---|---|
| 2026-11-23 (Thanksgiving week) | 1,344 | 2,108 (1,587 to 2,812), **outside** | 1,517 (1,233 to 2,094), inside |
| 2026-11-30 | 2,456 | 2,387 (1,785 to 3,323), inside | 2,407 (1,862 to 3,407), inside |

In past years, Thanksgiving week ran 27% to 46% below its neighboring weeks, and the Christmas week usually 24% to 43% below the week before. v1's single holiday input treated Thanksgiving like a one-day Monday holiday and predicted too small a dip. v2 improved the average miss in the three holiday weeks of the held-out year from 308 to 88 requests (1 week ahead), but that is only three weeks of evidence.

The v1 versus v2 comparison for the rest of the period really rests on the weeks of December 21 and December 28, where the two versions differ. That is a small sample, so I would treat it as an anecdote, not proof.

Final results will be added after the forecast period ends (mid-January 2027).

## What the data showed

- **Seasonality is strong.** Volume climbs from spring into summer and falls toward winter, with a sharp dip in holiday weeks.
- **Spikes.** January 2025 is driven by snow requests (about 7,800 that month). July 2023 and January 2024 show large jumps in brush collection (July 2023) and in trash and water requests (January 2024). I did not confirm the causes.
- **How people ask is changing.** Phone requests fell from about 54% of requests in 2021 to about 45% in 2026, while the mobile app grew from about 17% to 35%. The web form fell from about 25% to 14%. The app's share has been flat since 2024. (2021 covers March to December, and 2026 January to November.)
- **Resolution speed varies a lot by type of work.** For requests opened about September 2025 to early September 2026 (excluding the most recent 90 days), the share resolved within 30 days was about 98% for snow, 96% for animal services, health and environment, and parking, 91% for solid waste, 84% for streets, 79% for water and sewer, 76% for parks and trees, and 47% for neighborhood and property (property enforcement). These types of work aren't directly comparable, so this isn't a ranking of departments.

## Limitations

- One city, and a system that launched in March 2021, so the history is under six years.
- The forecast covers "core" requests only. Animal services and snow are excluded.
- Event weeks can't be forecast from past volume, and the held-out year contained none. The likely range does not cover them.
- No weather inputs. Weather isn't known 4 to 8 weeks ahead, so it can only help explain spikes.
- The city records resolution dates without times, so resolution times are whole calendar days. Of about 88,000 rows where the date looked earlier than the open time, all but 78 were same-day resolutions. The 78 true errors were dropped.
- "Resolved" is a status the city assigns, and its meaning can differ by type of work.
- Council district counts are totals, not rates per person, and about 5% of requests have no district.
- The city's data runs a couple of days behind the download date.

## Repository layout

```
notebooks/   01 explore, 02 baselines and models, 03 grading, 04 dashboard exports
outputs/     aggregate tables used by the dashboard, plus forecast snapshots
figures/     charts and dashboard screenshots
dashboard/   Power BI file (kc-311-dashboard.pbix)
```

## Run it yourself

1. Create and activate a virtual environment: `python -m venv .venv`
2. Install the packages: `pip install -r requirements.txt`
3. Download the 311 CSV from data.kcmo.org into a `data/` folder you create. The notebooks reference the filenames I used, so update the filename in each notebook to match your download.
4. Run the notebooks in order.
5. The `.pbix` file opens in Power BI Desktop (Windows). Its data sources point to CSVs on my computer. You can explore what's already loaded, but Refresh will fail unless you point the sources at your own copy of `outputs/`.