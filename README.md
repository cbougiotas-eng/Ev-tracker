# ⚡ EV Commute Tracker

A personal energy consumption tracker for EV commuters. Log your monthly work days, track kWh usage, and visualise your efficiency over time — all synced to the cloud.

**Live app → [cbougiotas-eng.github.io/ev-tracker](https://cbougiotas-eng.github.io/ev-tracker)**

---

## Features

- **Monthly logging** — enter work days and kWh/100km consumption rate
- **Variable consumption** — log multiple entries per month with different rates
- **Auto-load** — selecting a saved month fills the summary automatically
- **Cloud sync** — data stored in Firebase Firestore, accessible from any device
- **Statistics tab** — yearly KPIs, monthly bar chart, best/worst month
- **Dark theme** — clean professional UI optimised for mobile and desktop

---

## How to Use

### Logging a month
1. Open the app and go to the **Log** tab
2. Select the **month** you want to log
3. Enter the **number of work days** and the **kWh/100km** consumption for those days
4. Press **Add** — repeat if you had different consumption rates across different weeks
5. Press **Save Month to Records** when done

### Viewing records
Go to the **Records** tab to see your full monthly history with efficiency badges.

### Viewing statistics
Go to the **Statistics** tab to see:
- Yearly totals (energy, distance, work days, avg efficiency)
- Monthly bar chart
- Best and highest consumption months

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Hosting | GitHub Pages |
| Database | Firebase Firestore |
| Frontend | Vanilla HTML / CSS / JS |
| Fonts | Instrument Serif + Inter (Google Fonts) |

---

## Project Structure

```
ev-tracker/
├── index.html       # Full app — single file
└── README.md
```

---

## Configuration

The app is pre-configured with:
- **Round trip distance:** 74 km (fixed)
- **Firebase project:** ev-kw-tracker

To change the fixed distance, edit the `KM` constant in `index.html`:
```js
const KM = 74; // change this value
```

---

## Deployment

The app is hosted on **GitHub Pages** and connects directly to **Firebase Firestore**.

To update the app, simply replace `index.html` in the repository — GitHub Pages redeploys automatically within ~30 seconds.

---

## Data & Privacy

All data is stored in your own Firebase Firestore database under your Google account. No data is shared with third parties.

---

*Built with Claude — Anthropic*
