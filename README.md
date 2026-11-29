# Flinders Island Fire Tracker

A single-file web app for Flinders Island residents to follow the November 2026 bushfire with:

- official **TasALERT** and **Tasmania Fire Service** links (and **000** in an emergency)
- an interactive map with daily NASA satellite imagery and thermal hotspots
- every confirmed **Sentinel-2** overpass, with one-click True Colour and SWIR (burn-scar) views
- a revisitable historical log, plus notes you can save, export and share

Satellite imagery is for **situational awareness only**. It is not an official fire-ground map. Always follow TasALERT and Tasmania Fire Service.

The whole app is one file: `flinders-island-fire-tracker.html`. You can open it on a laptop from the file itself, but to share a single phone-friendly link with islanders, publish it for free using one of the options below.

---

## Publish it in 5 steps (pick one path)

### Path A — Netlify Drop (fastest, no account required for a short-lived link)

1. Open [https://app.netlify.com/drop](https://app.netlify.com/drop) on a computer (you can use it in a browser without installing anything).
2. Put `flinders-island-fire-tracker.html` in an empty folder on its own, and **rename the file to `index.html`** so the site opens automatically.
3. Drag that folder onto the Netlify Drop page and wait a few seconds for the upload to finish.
4. Netlify will give you a public address such as `https://random-name.netlify.app`. Copy it.
5. Send that link to residents (SMS, email, Facebook). They can open it on a phone browser; no app install is needed. For a longer-lived site, create a free Netlify account when prompted and keep the site.

### Path B — GitHub Pages (stable link, free)

1. Sign in at [https://github.com](https://github.com) and click **New repository**. Name it something like `flinders-island-fire-tracker`, and create it as a **Public** repository.
2. Upload `flinders-island-fire-tracker.html` to the repository, but **name the uploaded file `index.html`** (drag and drop on the repo page, then commit).
3. In the repo, open **Settings → Pages**. Under “Build and deployment”, set **Source** to **Deploy from a branch**, branch **main** (or `master`), folder **/ (root)**, and save.
4. Wait a minute, then return to Settings → Pages. GitHub will show the public site address, usually `https://YOUR-USERNAME.github.io/flinders-island-fire-tracker/`.
5. Share that address. Islanders can bookmark it on their phones. When you later replace `index.html` with an updated file, the same link stays valid.

---

## Using the app

- The red banner at the top is deliberate: check **TasALERT** before acting.
- Use the date slider (from 30 October 2026 through today) to step day-by-day. NASA daily true-colour tiles and VIIRS 375 m thermal hotspots follow the selected date.
- **Compare with 30 Oct pre-fire** splits the map (or switches the view) so you can see change since the pre-fire Sentinel-2 / NASA baseline.
- **Check for new Sentinel-2 passes** talks to the public Copernicus Data Space catalogue and adds any new scenes to the historical log (it also runs once when the page opens). If you are offline, the pre-loaded October–November 2026 catalogue still works.
- Notes are stored only in that phone or computer’s browser. Use **Export log (JSON)** to keep a backup or share an archive; **Import log (JSON)** merges another export into this device.

## Credit and data

- Sentinel-2 catalogue: Copernicus Data Space Ecosystem (STAC / OData), collection `sentinel-2-l2a` / `S2MSI2A`.
- Daily imagery and thermal hotspots: [NASA GIBS](https://nasa.gov) / FIRMS, no API key. Default true-colour layer is NOAA-20 VIIRS (Suomi NPP true-colour tiles were not publishing from 3 November 2026 at the time this file was built).
- Place coordinates: OpenStreetMap (Nominatim and Overpass).
- Evacuation centre: Flinders Council / Tasmania Fire Service — Flinders Arts and Entertainment Centre, 9 Patrick Street, Whitemark.
