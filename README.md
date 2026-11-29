# Sugaring Season Freeze-Thaw Tracker

A one-page website that shows how good each maple sugaring season has been in three Vermont towns, based on daily temperatures from 1990 to 2026.

It began as a student demo for a UVM course. The page says on screen that it uses modeled weather data, not official forecasts or station records. Please keep that notice.

---

## What the app does

1. A visitor picks a town: St. Albans (the default), Hardwick, or Manchester.
2. The page downloads the daily high and low temperature for that town for every day from January 1, 1990 to April 30, 2026.
3. For each year it looks only at **February 1 to April 30** and counts:
   - **Freeze-thaw days:** the low is below 32 °F and the high is above 32 °F.
   - **Strong sap days:** the low is 25 °F or colder and the high is 40 °F or warmer.
   - **Skipped days:** days where the high or the low is missing. These are not counted as either kind of day.
4. It shows the results as:
   - a bar chart with both counts for every year, plus a line for the **10-year average** of freeze-thaw days
   - a table of the 10 most recent seasons
   - a "How we count" section explaining the rules in plain language

There is no server, database, login, or API key. All the counting happens in the visitor's web browser.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: page layout, styling, and code. It has plain-language comments throughout. |
| `data/stalbans.json`<br>`data/hardwick.json`<br>`data/manchester.json` | Saved copies of the weather data, one per town. These are only used as a backup (see below). |
| `.claude/` | Settings for the AI coding tool that helped build this. The app doesn't need it, so you don't have to upload it. |

## Where the data comes from, and its license

- **Source:** [Open-Meteo](https://open-meteo.com/), using its Historical Weather API at `https://archive-api.open-meteo.com/v1/archive`.
- **What kind of data:** These are *modeled* values. A weather model estimates the temperature for a grid square several miles wide. They are not readings from a thermometer in each town.
- **License:** [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use and share the data as long as you credit Open-Meteo. The page footer gives that credit ("Weather data by Open-Meteo.com" and "Licensed CC BY 4.0"), so **don't remove the footer**.
- **Terms of use:** Open-Meteo's free API is meant for non-commercial use and has daily request limits. Before putting this on a public or high-traffic site, check the current [Open-Meteo terms](https://open-meteo.com/en/terms) to confirm your organization's use qualifies.
- **The chart library**, [Chart.js](https://www.chartjs.org/) version 4.4.1, loads from the cdn.jsdelivr.net CDN. It is free under the MIT license.

### The backup data

The page always asks Open-Meteo for fresh data first. If that request fails and **"Use saved data if the live weather service fails"** is ticked (it is by default), the page loads the matching file from `data/`. A yellow note then tells the visitor they are seeing saved data.

The saved files were downloaded on **November 29, 2026**. They hold exactly what the live request returns: daily highs and lows in °F from 1990-01-01 to 2026-04-30. They don't update themselves.

---

## How to change the towns

All three changes below are in `index.html`, plus one new data file.

### 1. Add the town to the town list in the code

Search for `const TOWNS` (in the section marked **"1. The towns we offer"**). Each line is one town:

```js
stalbans:   { name: "St. Albans", lat: 44.81, lon: -73.08, savedFile: "data/stalbans.json" },
```

- `stalbans` is a short code name. Use lowercase letters with no spaces.
- `name` is what visitors see.
- `lat` and `lon` are the latitude and longitude. Longitudes in Vermont are negative.
- `savedFile` is the backup file for this town.

Copy a line, edit it, and put a comma between lines.

### 2. Add it to the dropdown menu

Search for `<select id="town">`. Add an option whose `value` matches the code name from step 1:

```html
<option value="brattleboro">Brattleboro</option>
```

The **first** option in the list is the town that loads when the page opens.

To remove a town, delete its line in both places. You can also delete its file in `data/`.

### 3. Make a backup data file for the new town

Run this in a terminal (Mac: the **Terminal** app) from the project folder. Swap in the town's code name, latitude, and longitude:

```bash
curl -f -o data/brattleboro.json "https://archive-api.open-meteo.com/v1/archive?latitude=42.85&longitude=-72.56&start_date=1990-01-01&end_date=2026-04-30&daily=temperature_2m_max,temperature_2m_min&temperature_unit=fahrenheit&timezone=America%2FNew_York"
```

Open the file afterwards. It should start with `{"latitude":` and be about 300 KB. If the command fails, wait a minute and run it again.

### Changing the years covered

The years appear in **three** places, and all of them must match:

1. In `index.html`, search for `start_date` and `end_date` (in section **"2. Build the web address"**).
2. In `index.html`, search for `The saved copy covers`. This is the message visitors see when the backup is used.
3. The saved files in `data/`. Download them again with the new dates using the command above, once for each town.

Only extend `end_date` to the end of a sugaring season that has already finished. A partly finished season would show up as a low-count year.

---

## How to redeploy

This folder isn't connected to any hosting service or Git repository yet. To publish it or put out an update, upload **`index.html` and the whole `data/` folder**, keeping them side by side as they are now, to any service that hosts plain web pages. There's no build step. Two free options:

- **GitHub Pages:**
  1. Create a GitHub repository and upload `index.html` and `data/`.
  2. Go to **Settings → Pages**, choose **Deploy from a branch**, and pick `main` / root.
  3. The site appears at `https://<your-account>.github.io/<repository-name>/`.
  4. For updates, upload the changed files again. The site refreshes within a few minutes.
- **Netlify Drop** ([app.netlify.com/drop](https://app.netlify.com/drop)): drag the project folder onto the page. To update, drag the folder onto your site's **Deploys** page again.

### Testing on your own computer first

Double-clicking `index.html` opens the page and live data works. **The backup data does not work this way**, because browsers block pages opened from disk from reading other files. To test everything, start a small local web server from the project folder:

```bash
python3 -m http.server 8765
```

Then go to http://127.0.0.1:8765 in your browser. Press Ctrl+C in the terminal to stop the server.

### Quick check after any change

- [ ] Each town in the dropdown loads a chart and table.
- [ ] The green note says "Showing live data…".
- [ ] To test the backup, turn off Wi-Fi, reload, and choose a town. The yellow "saved data" note should appear. (This only works on a hosted site or through the local server above.)
- [ ] The banner and the footer links are still there.
- [ ] The page looks right on a phone.

---

## Known limitations

**About the data**
- **The data is modeled, not measured.** Each value is an estimate for a grid square several miles wide. Hilly towns such as Hardwick and Manchester can be noticeably colder or warmer than the model says, and this matters most on days near 32 °F.
- **The rules are simplified.** Real sap flow also depends on snow cover, sun, wind, tree health, and more. The page says so.
- **The day's high and low may not be in the right order.** The page doesn't check that the freeze happened before the thaw. A warm morning followed by a freezing evening still counts.
- **Days at exactly 32 °F aren't freeze-thaw days.** A low or high of exactly 32.0 °F fails the "below/above 32" test.
- **Leap years have one more day.** Seasons with a February 29 can score slightly higher.
- **Wholly missing dates aren't noticed.** The "skipped" count only catches days that come back with a blank temperature, not dates the service left out entirely.

**About the chart**
- **The 10-year average needs every year present.** It starts in 1999, the first year with 10 seasons behind it, and assumes there are no gaps between years.
- **The average line is missing from two descriptions.** Neither the chart's screen-reader description nor the "How we count" section mentions it.

**About how the page runs**
- **The saved backup files don't update themselves.** They need to be downloaded again by hand when the years change.
- **The backup doesn't work when the page is opened by double-clicking.** See "Testing on your own computer first."
- **The page needs two outside services:** Open-Meteo for live data, and cdn.jsdelivr.net for the chart library. If the chart library can't load, the page shows an error instead of a chart. The backup data doesn't help in that case.
- **Open-Meteo has usage limits.** Every page view and town change makes one live request. That's fine for a demo or small audience. A busy public site should check the [Open-Meteo terms](https://open-meteo.com/en/terms).
- **The page has no dark mode.** It always uses its light color scheme.
