# Indian Airlines Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0B1F6B)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Cleaning-217346)
![Excel](https://img.shields.io/badge/Excel-Dataset-217346?logo=microsoftexcel&logoColor=white)
![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?logo=kaggle&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Querying-4479A1?logo=postgresql&logoColor=white)
![Figma](https://img.shields.io/badge/Design-Figma-F24E1E?logo=figma&logoColor=white)

An interactive **Power BI** project that analyses airline performance, passenger trends, routes and profitability across five Indian airlines: **Air India, IndiGo, Akasa Air, SpiceJet and Star Air**.

![Dashboard](images/dashboard.png)

---

## Project Workflow

![Workflow](images/workflow.png)

---

## Business Requirements

The dashboard is built to answer questions an airline analyst or manager would ask:

1. Which airlines carry the most passengers, and how does that compare with their seat capacity?
2. How do passenger numbers change month to month?
3. Which airlines are the most profitable, and which are loss-making?
4. How do airlines compare on fuel efficiency, flight duration and CO2 emissions per passenger?
5. How do customer ratings differ between airlines?
6. Can users filter by airline, route and destination city to explore the data themselves?

---

## Dataset

| Item | Details |
|------|---------|
| Source | [Kaggle](https://www.kaggle.com/) (Indian Airlines flight data) |
| File | `Indian_Airlines_Dataset.xlsx` (available in this repository) |
| Main table | `Flight_Data`: flight-level records (airline, aircraft, departure, delays, ticket fare, baggage issues and more) |
| Lookup table | `Aircraft_Images`: airline name, airline code, aircraft display name, image URL and alt text |

---

## Data Cleaning (Power Query)

- Explored and queried the data using **SQL** to understand its structure and check quality
- Loaded the raw Excel data into Power Query
- Corrected column data types (dates, numbers, text)
- Removed duplicates, blanks and null values
- Standardised airline names and codes so they match across tables
- Renamed columns and removed unused ones to keep the model light

## Images Sheet

Power BI cannot pull logos or aircraft pictures from the raw dataset, so a separate **Aircraft_Images** sheet was created in Excel with one image URL per airline. It is linked to the flight data, so the aircraft picture on the dashboard changes automatically when an airline is selected.

---

## Dashboard Design (Figma)

The dashboard layout, colour theme and visual style were first designed in **Figma**, then recreated in Power BI. This includes the header, airline tabs, KPI cards, chart containers and the overall orange and navy branding, so the report looks like a polished product rather than a default Power BI page.

---

## Data Model

![Data Model](images/data_model.png)

| Table | Role |
|-------|------|
| `Flight_Data` | Fact table |
| `Aircraft_Images` | Dimension (lookup) table, linked many-to-one with `Flight_Data` |
| `MeasuresTable` | Dedicated table that stores all DAX measures |

## DAX Measures

| Measure | Purpose |
|---------|---------|
| Total Passengers | Total number of passengers for the selected airline |
| Seat Capacity | Passenger capacity of the selected airline |
| CO2 Per Passenger | Average CO2 emitted per passenger (kg) |
| Fuel Consumption | Fuel efficiency figure |
| Avg Flight Duration | Average flight duration |

---

## Dashboard Features

- Airline slicer to switch between the five airlines
- Route and Destination City filters
- Dynamic aircraft image that changes with the selected airline
- KPI cards: Passenger Capacity, Total Passengers, CO2 per Passenger, Fuel Efficiency, Avg. Flight Duration
- Airline Ratings (out of 5)
- Monthly Passenger Trend (line chart)
- Passengers by Airline (column chart)
- Estimated Profit by Airline (donut chart)

<details>
<summary><b>View each airline's dashboard</b></summary>

**Air India**
![Air India](images/dashboard_air_india.png)

**IndiGo**
![IndiGo](images/dashboard_indigo.png)

**Akasa Air**
![Akasa Air](images/dashboard_akasa_air.png)

**SpiceJet**
![SpiceJet](images/dashboard_spicejet.png)

**Star Air**
![Star Air](images/dashboard_star_air.png)

</details>

---

## Airline Comparison

| Airline | Capacity | Passengers | CO2 / Pax (kg) | Fuel Eff. | Avg Duration | Est. Profit |
|---------|---------:|-----------:|---------------:|----------:|-------------:|------------:|
| Air India | 2.3M | 1.89M | 42.2 | 239.60 | 168.28 | 11.70bn |
| IndiGo | 2.4M | 1.99M | 74.4 | 255.07 | 186.52 | 4.46bn |
| Akasa Air | 910.2K | 751.05K | 63.7 | 274.64 | 174.95 | 1.54bn |
| SpiceJet | 1.1M | 840.86K | 90.2 | 294.95 | 185.91 | 1.29bn |
| Star Air | 175.9K | 135.83K | 237.4 | 324.66 | 206.97 | -577.60M |

## Key Insights

- **IndiGo** carries the most passengers (1.99M), closely followed by **Air India** (1.89M).
- **Air India** has the highest estimated profit (11.70bn, about 64% of the 18.41bn total) and the lowest CO2 per passenger.
- **Star Air** is the only loss-making airline (-577.60M) and has the highest CO2 per passenger and longest average flight duration.
- **Akasa Air** is profitable (1.54bn) despite being a newer, smaller carrier.
- Passenger traffic peaks around **April to May** and falls towards the end of the year.

---

## Repository Structure

```
airline-analysis/
├── airline.pbix                  # Power BI report
├── Indian_Airlines_Dataset.xlsx  # Dataset
├── analytical report.docx.md     # Analytical report
├── powerbi.pdf                   # Project documentation (PDF)
├── images/                       # README images
└── README.md
```

## How to Use

1. Download `airline.pbix` and open it in **Power BI Desktop**.
2. If asked, point the data source to `Indian_Airlines_Dataset.xlsx`.
3. Click an airline tab at the top to switch views.
4. Use the Route and Destination City filters, and hover over charts for exact values.

## Skills Demonstrated

`Power BI` · `Data Visualisation` · `Data Cleaning` · `Power Query` · `DAX` · `SQL` · `Data Modelling` · `Excel` · `Figma` · `UI/UX Design` · `Dashboard Design` · `Business Analysis` · `Data Storytelling`

---

## Author

**Rishita Mekala**
GitHub: [@risheyyy](https://github.com/risheyyy)
