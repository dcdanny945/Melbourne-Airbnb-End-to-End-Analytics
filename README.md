# Melbourne Airbnb: End-to-End Analytics

An end-to-end analytics project that uses **Microsoft Fabric, PySpark and Delta Lake** to turn raw Airbnb data into a validated Snowflake Schema and an interactive **Data Studio** dashboard.

**[Open the interactive dashboard](https://datastudio.google.com/reporting/81726047-9498-449b-a941-b469170cb4f7)** (no sign-in needed)

> [!IMPORTANT]
> **This project analyses a single snapshot, not live data.** Inside Airbnb collected the listings on 17 and 18 September 2026. The results show how Melbourne's Airbnb market was advertised at that time. They do not show trends, confirmed bookings or current conditions.

**Status:** ETL, data modelling and interactive dashboard completed | Host segmentation planned

## 1. Business Problem

**Scenario (hypothetical):** A property management company looks after Airbnb homes for hosts and wants more clients in Melbourne. The snapshot contains thousands of hosts, so its sales team cannot contact everyone.

**Business question:** Which local government areas (LGAs) and which types of hosts should the company approach first?

| What the company needs to know | How the project measures it | Dashboard chart |
|---|---|---|
| Where are the most potential clients? | Number of target listings | Map and treemap |
| How much do similar homes charge across different LGAs? | Median nightly price for homes that sleep 3 to 4 guests | Bar chart |
| Where are there more open nights to fill? | Advertised availability over 90 days | Bubble chart |
| How strong is the competition in each LGA? | Share of entire homes run by large hosts | 100% stacked bar chart |

**Definitions used in this project:**

- **Bookable listing:** a listing with a valid price quote at the time of the snapshot.
- **Target listing:** a bookable entire home whose host has one to five listings. The cut-off of five is an assumption, but the same five LGAs have the most target listings with any cut-off from 1 to 20.
- **Large host:** a host with more than 20 listings, used as a proxy for professional operators.

## 2. Key Findings from the Snapshot

**Short answer:** Start with small hosts in the City of Melbourne for volume, and in Yarra Ranges for less competition.

The snapshot contains 8,257 target listings. Five LGAs hold 60% of them:

| LGA | Target listings | Median nightly price (AUD) | Advertised availability | Run by large hosts |
|---|---:|---:|---:|---:|
| City of Melbourne | 2,275 | $288 | 55% | 39% |
| Port Phillip | 976 | $320 | 52% | 25% |
| Yarra Ranges | 676 | $323 | 66% | 8% |
| Yarra | 604 | $329 | 47% | 21% |
| Stonnington | 440 | $305 | 54% | 21% |

Price and availability describe the target listings, and price covers homes that sleep 3 to 4 guests. The last column covers all bookable entire homes in each LGA.

- **The City of Melbourne has the most potential clients, but also the most competition.** Large hosts already run 39% of its bookable entire homes, the highest share of any LGA.
- **Yarra Ranges stands out among the smaller markets.** It has the highest advertised availability of the five LGAs (66%), and large hosts run only 8% of its entire homes. It also has the most target listings for large homes that sleep seven or more guests: 155, compared with 115 in the City of Melbourne.
- **Prices must be compared by home size.** Across all sizes, target listings in Yarra Ranges charge 28% more than those in the City of Melbourne ($370 vs $290). For homes that sleep 3 to 4 guests, the gap is only 12% ($323 vs $288).

## 3. Interactive Dashboard

**[Open the dashboard in Data Studio](https://datastudio.google.com/reporting/81726047-9498-449b-a941-b469170cb4f7)**

Four menus (LGA, room type, guest range and host size) filter every chart on both pages, so readers can test their own scenarios.

**Overview:** where the listings are and which LGAs have the most.

![Dashboard overview page](screenshots/Dashboard_Overview.png)

**LGA comparison:** price, open nights and competition.

![Dashboard LGA comparison page](screenshots/Dashboard_LGA_Comparison.png)

**To reproduce the findings table:**

1. Select `Entire home/apt` and `1-5 listings` for target listings and availability.
2. Add `3-4 guests` for the median price.
3. Set guest range and host size back to all, keep `Entire home/apt`, and read the `Over 20 listings` bars for the share run by large hosts.

## 4. What a Snapshot Can and Cannot Show

| This snapshot can show | It cannot show |
|---|---|
| How LGAs, room types and hosts compared in September 2026 | Growth, decline or seasonal trends |
| Which of the next 90 nights were advertised as available | Confirmed bookings, occupancy or revenue |
| One indicative price quote per listing | Daily prices or price changes |
| How many listings each host had | Who the guests were or what they spent |

- **Reading the 90-day window:** Nights close to the snapshot had already had more time to be booked, so availability is expected to rise across the window. This mainly reflects booking lead time, not a seasonal trend.
- **Reading high availability:** It means that more open nights were advertised. It does not prove that demand was low.
- **Using the results:** Any shortlist from this snapshot is a starting point. It should be checked against newer data before the company contacts any hosts.

## 5. Dataset

**Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), Melbourne release dated 16 September 2026, licensed under CC BY 4.0.

| Metric | Result |
|---|---:|
| Listings collected | 17 and 18 September 2026 |
| Availability window | 18 September to 16 December 2026 (90 days) |
| Unique listings | 25,715 |
| Bookable listings (valid price quote) | 19,004 (73.90%) |
| LGAs | 30 |
| Listing-date records | 2,314,350 |

- **Listings without a quote:** 92% of them had no available night in the next 365 days. Availability is therefore reported for bookable listings only.
- **Coverage:** Mornington Peninsula is not included because Inside Airbnb publishes it as a separate dataset.

## 6. Data Architecture

The project follows a **Medallion Architecture**:

- **Bronze:** Store the raw Listings and Neighbourhoods data. Calendar data moves straight from the raw CSV to Silver.
- **Silver:** Clean, standardise and validate data.
- **Gold:** Build Fact and Dimension tables for analysis.

### Pipeline Workflow

**NB02 Listings → NB01 Calendar → NB04 Gold**

**NB03 Neighbourhoods → NB04 Gold**

NB03 runs independently, while NB04 starts after the required Silver ETL activities succeed. NB05 handles exports separately.

![Microsoft Fabric Data Pipeline](screenshots/Data_Pipeline_Success.png)

### Gold Snowflake Schema

| Table | Grain |
|---|---|
| `dim_neighbourhood` | One row per LGA |
| `dim_listing` | One row per listing |
| `dim_date` | One row per date |
| `fact_availability` | One row per listing per date |

**Relationships:** `dim_neighbourhood → dim_listing → fact_availability ← dim_date`

![Gold Snowflake Schema](screenshots/SnowFlake_Schema.png)

## 7. Engineering Highlights

- **CSV Parsing:** Fixed embedded line-break issues that initially produced 46,525 incorrectly parsed records.
- **Data Quality:** Validated unique IDs, complete 90-day coverage and Fact-to-Dimension relationships.
- **Date Selection:** Started the window on 18 September, the latest collection date, to avoid 21,360 missing listing-date records.
- **Surrogate Keys:** Preserved existing Neighbourhood IDs using Delta MERGE.

**Validation Result:** 0 duplicate Fact Keys, 0 unmatched dimension keys and complete coverage for all 25,715 listings.

## 8. Project Notebooks

| Notebook | Purpose |
|---|---|
| NB01: Calendar ETL | Availability cleaning and 90-day validation |
| NB02: Listings ETL | CSV ingestion, cleaning and pricing fields |
| NB03: Neighbourhoods ETL | LGA standardisation |
| NB04: Gold Snowflake | Dimension and Fact Table modelling |
| NB05: Dashboard Export | Dashboard datasets and CSV/Parquet backups |

See the [data dictionary](docs/data_dictionary.md) for field definitions and the [CSV parsing notes](docs/csv_parsing_debugging.md) for the parsing fix.

## 9. Dashboard Datasets

| Dataset | Grain | Rows | Use |
|---|---|---:|---|
| `airbnb_listing_summary.csv` | One row per listing | 25,715 | Every chart in the dashboard |
| `airbnb_daily_availability.csv` | One row per date, LGA, room type and quote status | 13,590 | Kept for analysis by date |

**Advertised Availability Rate:** the average number of available nights per bookable listing, divided by 90.

## 10. Next Steps

- **Host segmentation:** Use unsupervised clustering to group similar hosts, so that the company can adapt its approach to each group.

---

**Skills:** Microsoft Fabric · PySpark · Delta Lake · ETL · Data Quality · Snowflake Schema · Dimensional Modelling · Data Aggregation · Data Studio · Data Visualisation
