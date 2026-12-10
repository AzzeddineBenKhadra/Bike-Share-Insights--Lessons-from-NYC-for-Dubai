# Bike-Share Insights: Lessons from NYC for Dubai

Citi Bike NYC demand analysis (October 2026). An interactive **Power BI** dashboard analysing **5.08 million** Citi Bike trips in New York City to understand **when** and **where** people ride, how members and casual riders differ, and where the system becomes unbalanced — with lessons for **Dubai's bike-share network (Careem Bike)**.

![Overview](images/01_overview.png)

---

## Business Question

> *Where and when is bike-share demand highest, how does rider behaviour differ, and which stations need operational attention (bikes piling up or running out)?*

**Target stakeholder:** a bike-share operations manager (e.g., Citi Bike, Careem Bike / RTA) responsible for fleet rebalancing and network planning.

---

## Dataset

| Item | Detail |
|---|---|
| Source | [Citi Bike System Data](https://citibikenyc.com/system-data) (official trip history) |
| Period | October 1–31, 2026 |
| Granularity | One row per trip |
| Raw rows | **5,088,365** |
| Rows after cleaning | **5,075,396** |
| Key fields | ride ID, bike type (classic / electric), start & end time, start & end station (name, ID, lat/long), rider type (member / casual) |

Citi Bike pre-filters staff/test trips and trips under 60 seconds before publishing.

---

## Tools & Skills

- **Power BI Desktop** – Power Query, data modelling, DAX, report design
- **Power Query (M)** – combining multiple CSVs, type handling, cleaning
- **DAX** – measures, `CALCULATE`, `USERELATIONSHIP`, `RANKX`, `TOPN`, calculated tables
- **Data modelling** – star schema with role-playing dimension

---

## Data Preparation

1. **Combined multiple CSVs** (the month is split into several files) using the Folder connector.
2. **Disabled automatic type detection** to protect text station IDs (e.g. `6131.10` would otherwise become `6131.1` and break station matching), then set types manually.
3. **Removed repeated header rows** created when combining multiple files.
4. **Added calculated columns:** `Duration (min)`, `Trip Date`, `Start Hour`.
5. **Cleaning rules:**
   - Removed trips with a missing end station (lost/unreturned bikes)
   - Removed trips shorter than 1 minute or longer than 24 hours

| Step | Rows |
|---|---|
| Raw | 5,088,365 |
| Removed | 12,969 (0.25%) |
| **Analysed** | **5,075,396** |

---

## Data Model (Star Schema)

![Data model](images/00_data_model.png)

| Table | Type | Description |
|---|---|---|
| `FactTrips` | Fact | One row per trip |
| `DimDate` | Dimension | Calendar table (weekday, weekend flag), marked as date table |
| `DimHour` | Dimension | Hours 0–23 with time bands (AM Peak 7–9, PM Peak 16–19, Off-peak) |
| `DimStation` | Dimension | One row per station (ID, name, averaged lat/long), built in DAX from start + end stations |

**Role-playing dimension:** `DimStation` connects to `FactTrips` twice — an **active** relationship on the start station and an **inactive** one on the end station, activated with `USERELATIONSHIP` to count arrivals.

---

## Key DAX Measures

```DAX
Total Trips      = COUNTROWS( FactTrips )
Avg Daily Trips  = AVERAGEX( VALUES( DimDate[Date] ), [Total Trips] )
Member Share %   = DIVIDE( CALCULATE( [Total Trips], FactTrips[member_casual] = "member" ), [Total Trips] )
E-bike Share %   = DIVIDE( CALCULATE( [Total Trips], FactTrips[rideable_type] = "electric_bike" ), [Total Trips] )
Peak Share %     = DIVIDE( CALCULATE( [Total Trips], DimHour[Time Band] <> "Off-peak" ), [Total Trips] )

Trips Ended      = CALCULATE( [Total Trips], USERELATIONSHIP( FactTrips[end_station_id], DimStation[Station ID] ) )
Net Flow         = [Trips Ended] - [Total Trips]      -- arrivals minus departures
Station Rank     = IF( HASONEVALUE( DimStation[Station Name] ), RANKX( ALL( DimStation ), [Total Trips] ) )

Top 10 Share % =
VAR Top10 = TOPN( 10, ALL( DimStation ), [Total Trips] )
RETURN DIVIDE( CALCULATE( [Total Trips], Top10 ), CALCULATE( [Total Trips], ALL( DimStation ) ) )
```

**Design choice:** the weekday × hour heatmap uses **Avg Daily Trips** instead of Total Trips. October 2026 starts on a Thursday, so Thu/Fri/Sat occur 5 times and other weekdays only 4 — totals would unfairly inflate those days.

---

## Dashboard Pages

### 1. Overview
KPIs, daily trend, rider type and bike type split.

![Overview](images/01_overview.png)

### 2. When People Ride
Weekday × hour heatmap, hourly pattern by rider type, weekday vs weekend rider mix, peak-hour share.

![When People Ride](images/02_when_people_ride.png)

### 3. Where People Ride
Station map (built from coordinates with a scatter plot), top 10 stations, Net Flow (where bikes pile up / run out), station detail table, time-band slicer.

![Where People Ride](images/03_where_people_ride.png)

### 4. Routes *(in progress)*
### 5. Lessons for Dubai *(in progress)*

---

## Key Insights

**Demand**
- **5.08M trips** in October — an average of **~164K trips per day**.
- **Two sharp dips around Oct 4 and Oct 11** stand out against otherwise stable demand. <!-- TODO: confirm cause, e.g. NYC weather on those dates -->

**Riders & bikes**
- **Members make up 82.2% of trips** — Citi Bike is primarily a commuter / regular-user system.
- **E-bikes account for 73.5% of trips** (3.7M vs 1.3M classic) — riders strongly prefer electric.
- **Casual riders' share rises from 15.7% on weekdays to 24.3% on weekends.**

**Timing**
- **The evening commute is the busiest time of the week:** Tue–Thu at 5 PM average **~19,000 trips per hour**.
- **Weekdays show two commute peaks (8 AM and 5–6 PM), driven by members**; casual riders stay fairly flat through the day.
- **Weekends behave differently:** demand peaks mid-afternoon (≈1–3 PM), and late-night riding (12–2 AM) is roughly **2–4× higher** than on weekdays.
- **48.3% of all trips happen in just 7 peak hours** (7–9 AM, 4–7 PM).

**Stations**
- **Busiest station:** W 21 St & 6 Ave (**18,499 departures**).
- **Demand is highly distributed:** the top 10 stations account for only **~3%** of trips across roughly 2,000 active stations — the network's value comes from density, not a few hubs.
- Over the full month, busy stations are close to balanced; imbalances appear **by time of day** (see AM vs PM Peak in the Time Band slicer).

---

## Lessons for Dubai (preliminary)

Dubai's bike share, **Careem Bike** (operated with RTA), passed **10 million trips** between its launch in February 2020 and April 2026, and has grown from 71 to **210 stations** with **2,000+ bikes** across 49 communities. In 2023, **76%** of its trips were first- and last-mile journeys. *(Sources below.)*

Based on the NYC analysis:
1. **Plan rebalancing around the evening peak.** NYC's busiest hour is 5 PM on weekdays; bike availability at that time matters most.
2. **Density beats hubs.** With the top 10 stations carrying only ~3% of NYC trips, expanding coverage (more stations, closer together) is likely to drive more usage than enlarging a few big stations.
3. **Connect stations to metro stations.** Strong commuter peaks in NYC support Dubai's first/last-mile focus around Metro stations.
4. **Weekend leisure demand is different.** Stations near beaches, promenades and leisure districts (e.g., Marina, JBR) need weekend-specific planning.
5. **Electric drives adoption.** NYC riders chose e-bikes for 73.5% of trips — consistent with Careem Bike's fully pedal-assisted fleet.

---

## Data Quality & Validation

- 12,969 trips (0.25%) removed using documented rules.
- **Net Flow totals to 0** across all stations — every trip that starts also ends, confirming the start/end station relationships are correct.
- A small number of trips end at **Jersey City** stations (visible at the western edge of the station map).
- Station coordinates are **averaged per station**, since e-bike trips record slightly different GPS positions.

---

## Limitations

- One month of data only — no seasonality.
- No weather data joined (yet); dips are flagged but not explained by data.
- No street-level basemap: the station map is a coordinate scatter plot (Azure Maps requires a signed-in account).
- Dubai comparisons use published aggregate figures; Careem Bike trip-level data is not publicly available.

---

## Next Steps

- Finish **Routes** and **Lessons for Dubai** pages
- Join NYC weather data to explain demand dips
- Compare a summer vs winter month
- Neighbourhood-level analysis (assign stations to NYC neighbourhoods with Python)

---

## Repository Structure

```
├── powerbi/                   # Power BI project (.pbip) files
├── data/README.md             # How to download the data
├── images/                    # Dashboard screenshots
│   ├── 00_data_model.png
│   ├── 01_overview.png
│   ├── 02_when_people_ride.png
│   └── 03_where_people_ride.png
└── README.md
```

**To open:** install [Power BI Desktop](https://powerbi.microsoft.com/desktop/), open the `.pbip` file, and point the folder source to your downloaded Citi Bike CSVs for October 2026.

---

## Sources

- Citi Bike – [System Data](https://citibikenyc.com/system-data)
- WAM – [10 million cycling trips through Careem Bike since its launch](https://www.wam.ae/en/article/bzmom88-million-cycling-trips-through-careem-bike-since) (April 2026)
- Gulf News – [How cycling becomes a key part of Dubai transport](https://gulfnews.com/uae/transport/how-cycling-becomes-a-key-part-of-dubai-transport-1.500501341)
- Dubai Media Office – [RTA and Careem celebrate 7 million bike rides in Dubai](https://www.mediaoffice.ae/en/news/2024/october/29-10/rta-and-careem-celebrate-7-million-bike-rides-in-dubai)

---

## Author

**Azzeddine Ben Khadra** — Aspiring Data Analyst | Smart Mobility & Urban Data
[LinkedIn](https://www.linkedin.com/in/azzeddine) · [Portfolio](https://azzeddinebk.com) · [Other project: Smart Mobility Studio](https://smartmobility.streamlit.app/)
