# AIRLINE 360

**Airline Operations & Intelligence Platform**  
Created by **Yash Shelke**

AIRLINE 360 is an independent data analytics dashboard focused on airline operational performance, with Delta Air Lines as the primary carrier for the current analysis. It presents selected published U.S. Department of Transportation (U.S. DOT) and Bureau of Transportation Statistics (BTS) aggregate statistics in an interactive interface.

> This is an independent portfolio project. It is not affiliated with or endorsed by Delta Air Lines, the U.S. Department of Transportation, or the Bureau of Transportation Statistics.

## Live dashboard

- **Production website:** https://airline-360-yashshelke.vercel.app
- **Source repository:** https://github.com/yashshelke9129-droid/AIRLINE-360

## Current dashboard modules

- Executive overview — published Delta operating summary and high-level KPIs.
- Monthly performance — monthly on-time arrival trend and comparable year-to-date values.
- Carrier benchmark — September 2026 reporting-carrier comparison.
- Delay intelligence — delay-cause breakdown for Delta.
- Cancellations — September and year-to-date cancellation statistics.
- Data & methodology — source links, metric definitions, reporting bases and limitations.

## Data provenance

The current dashboard uses published aggregate values from the U.S. DOT Air Travel Consumer Report, November 2026 release, reporting September 2026 results. The source tables used by the dashboard include:

- Table 1A — reporting operating-carrier on-time performance.
- Table 1B — marketing-carrier monthly on-time performance.
- Table 1D — year-to-date carrier performance.
- Table 6A / 6C — cancellations and diversions.
- Table 7A — delay causes.

Primary sources:

- [U.S. DOT Air Travel Consumer Report — November 2026](https://www.transportation.gov/sites/dot.gov/files/2026-11/November%202026%20ATCR%2011-19-2026.pdf?pubDate=20261128)
- [BTS TranStats — Airline On-Time Performance](https://www.transtats.bts.gov/ONTIME/Index.aspx)
- [BTS release information](https://www.transtats.bts.gov/releaseinfo.asp)
- [BTS On-Time Performance table profile](https://www.transtats.bts.gov/TableInfo.asp?QO_fu146_anzr=b0-gvzr&gnoyr_VQ=FGJ)

### Data scope and limitations

The current dashboard contains **published aggregate records**. It does not yet ingest the full flight-by-flight BTS CSV dataset, and it does not contain airline-internal data, private passenger records, live flight locations, or verified individual flight itineraries. For that reason, the application intentionally does not invent flight numbers, flight rows, route-level operational histories, or live tracking details.

Some dashboard views rely on different BTS reporting bases. The monthly trend uses the Delta Air Lines sub-row from the marketing-carrier monthly table, while the monthly operating summary and carrier comparison use reporting operating-carrier tables. Year-to-date measures use the corresponding YTD reporting table. The UI labels these bases rather than treating them as interchangeable.

A few percentages are calculated from published counts, such as year-to-date cancellation rates. These are derived descriptive values, not separately reported predictive outputs.

## Technology

- HTML5, CSS3 and vanilla JavaScript
- Canvas-based charts (no charting dependency)
- Responsive layout and CSS motion effects
- Node.js build script for static output
- Vercel deployment

## Run locally

Requirements: Node.js 20 or later.

```bash
npm install
npm run build
```

The generated static website is written to `dist/index.html`. You can open the generated file directly or serve the `dist` folder with any static web server.

For a quick local server after building:

```bash
npx serve dist
```

## Project structure

```
AIRLINE-360/
├── index.html       # Dashboard UI, embedded data, charts and interactions
├── build.mjs        # Copies the static site into dist/
├── package.json     # Build scripts
├── vercel.json      # Static deployment configuration
├── .gitignore
└── README.md
```

## Planned development

- Automated BTS monthly and flight-level ingestion pipeline.
- Data validation, transformation and PostgreSQL storage.
- Flight delay classification with chronological train/validation/test splits.
- Delay-duration modelling and baseline comparison.
- Model evaluation, calibration, explainability and drift monitoring.
- Flight-level route and airport analysis after loading validated records.
- API-backed dashboard instead of embedded aggregate constants.

## Attribution

Dashboard concept, implementation and presentation: **Yash Shelke**.  
Public-data source: U.S. DOT / BTS, with links provided in the application.
