# Bolt-Urban-Transport-Data
**DB Squad Urban Transport Analytics** — An Oracle SQL database system analyzing 50,000 South African ride-hailing trips across 7 metro areas to evaluate cancellation root causes, safety concern metrics, and fleet quality [81, 82, 90–99].

```
# 🚗 Urban Transport Data Analysis — Trip Cancellations, Safety Metrics &amp; Fleet Quality Control

![Database]([suspicious link removed])
![Tools]([suspicious link removed])
![Course]([suspicious link removed])
![Institution]([suspicious link removed])

An enterprise database system and advanced analytical framework designed to evaluate trip reliability, safety incidents, driver rating dynamics, and fleet performance across major South African metropolitan areas (Johannesburg, Pretoria, Vanderbijlpark, Cape Town, Durban, Gqeberha, and Potchefstroom) [1-4].

---

## 👥 Project Team — DB Squad (Group Project)

Engineered and implemented for the **CMPG321 (Advanced Database Systems Project)** course at **North-West University (NWU)** [1, 3]:

* **Liya Mbonwa** — *Group Leader* [1]
* **Theko Motlogi** ([@thekomotlogi05-maker](https://github.com/thekomotlogi05-maker)) [1]
* **Siyamvuyela Hloba** [1]
* **Zinhle Thabethe** [1]
* **L.S. Jay Jack** [1]

---

## 🌟 Key Project Highlights

* **Dataset Scale**: Analyzed 50,000 trip requests, 800 drivers, 1,200 riders, and 800 registered vehicles across 7 South African metropolitan cities and 9 demand zones [90–99, 107].
* **3NF Normalized Oracle Schema**: Implemented 8 normalized tables prefixed with `P2_` (`P2_CITIES`, `P2_ZONES`, `P2_DRIVERS`, `P2_RIDERS`, `P2_VEHICLE_MODELS`, `P2_VEHICLES`, `P2_TRIPS`, and `P2_SAFETY_REVIEWS`) eliminating transitive dependencies and update anomalies [5-7].
* **Cancellation Root-Cause Analysis**: Evaluated 16,669 cancelled trips across 6 primary operational categories (*Changed Mind, Driver Too Far, Safety Concern, Rider No-Show, Pricing Surge, Traffic Delay*) [8, 9].
* **Direct Standardization &amp; Zone-Mix Weighting**: Applied direct standardization via Common Table Expressions (CTEs) to compare cohort cancellation rates fairly across a uniform pickup zone mix [10, 11].
* **Analytical SQL Pipeline**: Built 23 production-ready SQL analytics scripts utilizing window functions (`SUM() OVER`, `RANK()`), CTEs, multi-table joins, subqueries, and grouping aggregations [12, 13].
* **Data Integrity &amp; Triggers**: Enforced PL/SQL validation triggers, native `DATE`/`TIMESTAMP` types, foreign key integrity, domain check constraints, and transaction savepoints (`SAVEPOINT`) [5, 14, 15].

---

## 📐 Database Architecture &amp; Entity-Relationship Schema

The database relies on an 8-table relational model centered around the `P2_TRIPS` fact table [5, 7]:

```

┌─────────────┐ ┌─────────────┐ │ P2\_CITIES ├──────&lt;│ P2\_ZONES │ └──────┬──────┘ └──────┬──────┘ │ (1,N) │ (1,N) ├─────────────────────┼──────────────────────┐ │ │ │ ▼ ▼ ▼ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │ P2\_DRIVERS │ │ P2\_RIDERS │ │ P2\_TRIPS │ └──────┬──────┘ └──────┬──────┘ └──────┬──────┘ │ (1,1) │ (1,N) │ (1,0..1) ▼ │ ▼ ┌─────────────┐ │ ┌───────────────────┐ │ P2\_VEHICLES │◄─────────────┘ │ P2\_SAFETY\_REVIEWS │ └──────┬──────┘ └───────────────────┘ │ (N,1) ▼ ┌───────────────────┐ │ P2\_VEHICLE\_MODELS │ └───────────────────┘

```

### Table Definitions [5-7]

| Table Name | Primary Key | Foreign Keys / Constraints | Description |
| :--- | :--- | :--- | :--- |
| `P2_CITIES` | `city_name` | — | Master city list (7 SA metros) &amp; province mappings [5, 6]. |
| `P2_ZONES` | `zone_id` | `FK: city_name` | Pickup demand zones mapped explicitly to operating cities [5]. |
| `P2_DRIVERS` | `driver_id` | `FK: operating_city` | Driver profiles, ratings (4.10–5.00), &amp; lifetime trip metrics [4, 5]. |
| `P2_RIDERS` | `rider_id` | `FK: home_city` | Rider demographics, contact details, &amp; preferred payment methods [5, 16]. |
| `P2_VEHICLE_MODELS`| `model_id` | `UNIQUE(make, model)` | Master vehicle catalogue containing 8 makes &amp; 9 models [5, 17]. |
| `P2_VEHICLES` | `vehicle_id` | `FK: model_id`, `UQ/FK: driver_id` | Registered vehicle fleet details, category tier, &amp; model year [5, 17]. |
| `P2_TRIPS` | `trip_id` | `FK: rider_id, driver_id, zone_id` | Central transaction fact log of 50,000 ride requests [5, 8, 18]. |
| `P2_SAFETY_REVIEWS`| `trip_id` | `PK/FK: trip_id` | Safety concern incident review and audit workflow table [5, 7]. |

---

## 📊 Key Findings &amp; Analytical Insights

1. **Cancellation Distribution**: Cancellations affect **33.34%** of all trip requests (16,669 / 50,000) [19]. No single reason dominates: *Changed Mind* accounts for 17.33%, followed by *Driver Too Far* (17.09%), *Safety Concern* (16.68%), *Rider No-Show* (16.43%), *Pricing Surge* (16.25%), and *Traffic Delay* (16.22%) [9].
2. **Safety Incident Analysis**: Reported safety concerns represent **5.56% of total requests** (2,780 trips) [19, 20]. High-density zones such as *Sandton* (6.18%) and specific categories like *Johannesburg Comfort* (6.70%) show peak concern rates [20, 21].
3. **Fleet &amp; Driver Rating Dynamics**: Correlation analysis across 800 drivers revealed no linear relationship between vehicle age and driver ratings ($r = -0.0174$) or between driver ratings and cancellation rates ($r = -0.0046$), proving operational disruptions are driven more by dispatch and location factors than driver ratings alone [22-25].

---

## 🛠️ Tech Stack &amp; Execution Commands

* **Database Engine**: Oracle Database 19c+ [5]
* **Development Environment**: Oracle SQL Developer / PL/SQL [5, 26]
* **Analytical Methods**: SQL Window Functions (`OVER`), Common Table Expressions (CTEs), Direct Standardization, B-Tree Indexing (`P2_IX_TRIPS_ZONE_TIME`) [10, 12, 27]

### SQL Execution Order [26, 28]

```sql
-- 1. Initialize schema and objects
@sql/01_schema.sql;

-- 2. Validate row counts and integrity assertions
@sql/05_validate.sql;

-- 3. Execute main analysis queries (Q01 to Q23)
@01_RUN_ANALYSIS.sql;

-- 4. Run transaction savepoint demonstration
@02_DEMO.sql;

```

---

## 🏫 Academic Context

* **Course**: CMPG321 — Advanced Database Systems[1][3]
* **Institution**: North-West University (NWU), Potchefstroom Campus[1][3]
* **Project Track**: Trip Cancellations, Safety Metrics &amp; Fleet Quality Control[1]

```

---

💡 **Tip**: Adding this README to your repository will complete your GitHub portfolio alongside your MovieCloud project, giving recruiters a clear look at your advanced Oracle SQL expertise!
```
