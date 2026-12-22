# COSMO 2.8 km — hourly 2 m temperature tables

Reads the 2 m temperature maps of the Israel Meteorological Service's COSMO 2.8 km model, as shown on
<https://www.weather1.live/maps/>, turns the map colours back into degrees and publishes them as tables.

- Area: 29–34 °N, 34–36 °E, on a 0.025° grid (81 × 201 = 16,281 points).
- Each run has 91 hourly forecasts (+0 h to +90 h). Times are UTC.
- Values are in °C, in **1 °C bands**, because they are read from the map colours and are not the model's raw output.
  Lakes and the Dead Sea show water-surface temperatures.

## Data (GitHub Pages)

A GitHub Actions job runs every hour at :05 UTC. When a new model run appears, it rebuilds the site and keeps the newest **5 runs**.
The site has one CSV file per run:

| Path | Contents |
|---|---|
| `runs/<run>.csv` | e.g. `runs/2026-12-22T12Z.csv`: one row per grid point, `lat,lon` then one column per forecast hour (header = valid time, UTC). About 4.5 MB |
| `runs.json` | Index of kept runs, newest first, with each run's time, bounds and columns; `latest_file` names the newest CSV |

Grid coordinates have three decimals and are multiples of 0.025. An empty cell means no value could be read there.

## Running it yourself

Needs Node 18 or newer. No packages to install.

```
node grab-temps.mjs                         # tables into ./out/runs/<run>/
node grab-temps.mjs --out data --site _site # also build the site (runs.json + runs/<run>.csv) into ./_site
```

Options: `--keep <n>` (runs to keep, default 5), `--force` (process the run even if it is unchanged),
`--restore-from <url>` (if the data folder is empty, download the kept runs from a published site first).

## How the workflow works

`.github/workflows/update.yml`:

1. Restores the `data/` folder (kept runs and the last-seen run) from the Actions cache. If the cache has expired, it downloads them from the live site.
2. Runs the script. If the model run hasn't changed, it stops there and nothing is deployed.
3. Otherwise it adds the new run, drops the oldest beyond 5, builds `_site/` and deploys it to GitHub Pages.

Nothing is committed to the repository and no Releases are used. Each deploy replaces the whole site.

Use of the source images is subject to weather1.live's and the IMS's terms.
