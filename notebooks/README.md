# Melbourne Airbnb: End-to-End Analytics

An end-to-end analytics project that uses **Microsoft Fabric, PySpark and Delta Lake** to turn raw Airbnb data into a validated Snowflake Schema and dashboard-ready datasets.

> [!IMPORTANT]
> **This project analyses a single snapshot, not live data.** Inside Airbnb collected the listings on 17 and 18 September 2026. The results show how Melbourne's Airbnb market was advertised at that time. They do not show trends, confirmed bookings or current conditions.

**Status:** ETL, data modelling and dashboard datasets completed | Dashboard in progress | Host segmentation planned

## 1. Business Problem

**Scenario (hypothetical):** A property management company looks after Airbnb homes for hosts and wants more clients in Melbourne. The snapshot contains thousands of hosts, so its sales team cannot contact everyone.

**Business question:** Which local government areas (LGAs) and which types of hosts should the company approach first?

| What the company needs to know | How the project measures it |
|---|---|
| Where are the most potential clients? | Number of target listings |
| How much do similar homes charge? | Median nightly price for homes that sleep 3 to 4 guests |
| Where are there more open nights to fill? | Advertised availability over 90 days |
| How strong is the competition? | Share of entire homes run by large hosts |

**Definitions used in this project:**

- **Bookable listing:** a listing with a valid price quote at the time of the snapshot.
- **Target listing:** a bookable entire home whose host has one to five listings.
- **Large host:** a host with more than 20 listings, used as a proxy for professional operators.

## 2. What a Snapshot Can and Cannot Show

| This snapshot can show | It cannot show |
|---|---|
| How LGAs, room types and hosts compared in September 2026 | Growth, decline or seasonal trends |
| Which of the next 90 nights were advertised as available | Confirmed bookings, occupancy or revenue |
| One indicative price quote per listing | Daily prices or price changes |
| How many listings each host had | Who the guests were or what they spent |

- **Reading the 90-day window:** Nights close to the snapshot had already had more time to be booked, so availability is expected to rise across the window. This mainly reflects booking lead time, not a seasonal trend.
- **Reading high availability:** It means that more open nights were advertised. It does not prove that demand was low.
- **Using the results:** Any shortlist from this snapshot is a starting point. It should be checked against newer data before the company contacts any hosts.

## 3. Dataset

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

## 4. Data Architecture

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

## 5. Engineering Highlights

- **CSV Parsing:** Fixed embedded line-break issues that initially produced 46,525 incorrectly parsed records.
- **Data Quality:** Validated unique IDs, complete 90-day coverage and Fact-to-Dimension relationships.
- **Date Selection:** Started the window on 18 September, the latest collection date, to avoid 21,360 missing listing-date records.
- **Surrogate Keys:** Preserved existing Neighbourhood IDs using Delta MERGE.

**Validation Result:** 0 duplicate Fact Keys, 0 unmatched dimension keys and complete coverage for all 25,715 listings.

## 6. Project Notebooks

| Notebook | Purpose |
|---|---|
| NB01: Calendar ETL | Availability cleaning and 90-day validation |
| NB02: Listings ETL | CSV ingestion, cleaning and pricing fields |
| NB03: Neighbourhoods ETL | LGA standardisation |
| NB04: Gold Snowflake | Dimension and Fact Table modelling |
| NB05: Dashboard Export | Dashboard datasets and CSV/Parquet backups |

See the [data dictionary](docs/data_dictionary.md) for field definitions and the [CSV parsing notes](docs/csv_parsing_debugging.md) for the parsing fix.

## 7. Dashboard Datasets

| Dataset | Grain | Rows |
|---|---|---:|
| `airbnb_listing_summary.csv` | One row per listing | 25,715 |
| `airbnb_daily_availability.csv` | One row per date, LGA, room type and quote status | 13,590 |

**Advertised Availability Rate:** `SUM(available_listing_days) / SUM(total_listing_days)`, filtered to `has_valid_quote = 1`.

## 8. Next Steps

- **Interactive dashboard:** Build a Data Studio (formerly Looker Studio) dashboard that answers the four questions in Section 1. Every page will show the snapshot date. Key findings will be added here once the dashboard is complete.
- **Host segmentation:** Use unsupervised clustering to group similar hosts, so that the company can adapt its approach to each group.

---

**Skills:** Microsoft Fabric · PySpark · Delta Lake · ETL · Data Quality · Snowflake Schema · Dimensional Modelling · Data Aggregation
