# Bluewater Catfish Farm Management System

A responsive, browser based farm operations dashboard for small and growing catfish farms. Bluewater brings stock counts, feed use, growth samples, pond conditions, mortality, and farm finances into one practical workspace.

![Bluewater dashboard preview](assets/dashboard-preview.svg)

## Features

- **Farm dashboard** with live population, estimated biomass, recent feed usage and cost, recorded revenue and expenses, growth history, recent activity, and latest water readings.
- **Stock management** for pond stocking events, species, quantities, unit costs, and notes. Current live fish are calculated as stocked fish less recorded mortality.
- **Feeding records** for date, pond, feed type, quantity, and per kilogram cost. Feed totals and costs roll into the dashboard and estimated farm profit.
- **Daily feed calculator** using population × average fish weight × feeding percentage. The output is converted to kilograms per day.
- **Growth tracking** with sample size and average weight, historical chart, and estimated biomass using the latest average sampled weight.
- **Water quality log** for temperature, pH, dissolved oxygen, and ammonia, with a simple range based prompt to review readings.
- **Mortality log** with pond, deaths, and notes. Survival rate is calculated against cumulative recorded stocking.
- **Financial ledger** for operating expenses and revenue, with an estimated net profit after feed and other recorded expenses.
- **Reports and data portability** with JSON export/import and a restore-demo-data action.
- **Responsive layouts** for desktop, tablet, and mobile screens.

## Run locally

No build tools, package manager, backend, or account is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local web server, run from this folder:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Data and privacy

Farm records are saved in the browser's `localStorage` on the device and browser where the app is used. The app does not send farm data to a server. Clearing browser storage or changing browsers/devices will not transfer records, so use **Export farm data** to download a JSON backup and **Import backup** to restore it elsewhere. Imported files should be backups exported by this app.

The included sample farm is illustrative. Choose **Reports → Reset to demo data** to restore it; this replaces records stored in the current browser. Export a backup first if needed.

## Calculation notes

- **Live population** = total fish stocked − total deaths recorded (floored at zero).
- **Survival rate** = live population ÷ total fish stocked × 100.
- **Latest average weight** = the average weight from the newest growth sample.
- **Estimated biomass (kg)** = live population × latest average weight (g) ÷ 1,000.
- **Recommended feed (kg/day)** = population × average weight (g) × feeding rate (%) ÷ 100 ÷ 1,000.
- **Net profit estimate** = recorded revenue − recorded operating expenses − feed costs from feeding records.

These figures are management estimates. Sampling quality, unrecorded events, feed waste, harvests, and timing can affect actual results. Record harvested fish as a separate finance revenue transaction and include removals in mortality notes as appropriate; the current stock calculation treats all recorded deaths as population losses.

## Project structure

```text
.
├── index.html          # App structure and navigation
├── src/
│   ├── app.js          # State, calculations, forms, charts, and persistence
│   └── styles.css      # Responsive visual system
├── assets/
│   └── dashboard-preview.svg
└── README.md
```

## Technology

Semantic HTML, modern CSS, and vanilla JavaScript. The application uses browser localStorage and Canvas for charts, with no runtime dependencies.

## License

MIT. See [LICENSE](LICENSE).

