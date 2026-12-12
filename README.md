# ❄ Thin Ice

**Is that pond frozen enough?** Tap any lake or pond on the map and Thin Ice estimates how thick the ice probably is today, and when it should reach the local safety minimum (6 in in Rhode Island).

**Live site:** https://fjosipov.github.io/thin-ice/

Built in one day at the PVD Code & Coffee Winter '26 Hackathon (Providence, RI).

## The problem

You can't see ice thickness from the shore, and nobody measures the ice on your local pond. People guess, and every winter some of them fall through.

## How it works

1. **Weather for the exact spot.** Daily average air temperatures for the tapped point from [Open-Meteo](https://open-meteo.com/): the last 92 days plus a 16-day forecast.
2. **Freezing degree-days.** Each day adds 32°F minus its average temperature (warm days subtract, never below zero).
3. **Ice growth.** The U.S. Army Corps of Engineers' modified Stefan equation: `thickness (in) = C × √(freezing degree-days °F)`, with C = 0.5–0.7 for an average lake with snow (0.12–0.41 for rivers).
4. **Verdict.** The cautious (low) estimate is compared with the local minimum: in Rhode Island, the DEM's uniform 6 in; elsewhere, the Minnesota DNR's 4 in of new, clear ice. The app never says "safe".
5. **Forecast.** The same math on the forecast gives the date the ice should reach that minimum.
7. **Past winters.** The same model run on 10 winters of daily temperatures (Open-Meteo historical archive), cached per ~11 km cell in Firebase: how often the spot freezes enough, the typical ready date, and this winter vs usual.
8. **Community reports.** Visitors post ratings, measured thickness and comments, stored in Firebase Realtime Database (REST API).
6. **Which lake?** The app reads the OpenStreetMap tile colour under the tap to tell water from land, then finds the lake's name through [Photon](https://photon.komoot.io/). It flags land taps, rivers (switching to river coefficients) and salt water.

## Limits

- Ice is uneven: currents, springs, inflows and cracks can't be seen from weather data.
- The formula assumes the water has already frozen over, so it can read high early in the season.
- Even site-fitted degree-day models miss by a few centimetres (NOAA found ~7 cm average error at Great Lakes sites), so the verdict uses the low end.
- This is an estimate, not a guarantee. Always measure the ice before you go out.

## Tech stack

- Plain HTML, CSS and JavaScript in one file, no build step
- [Leaflet](https://leafletjs.com/) map with [OpenStreetMap](https://www.openstreetmap.org/copyright) tiles
- [Open-Meteo](https://open-meteo.com/) weather API (no key)
- [Photon](https://photon.komoot.io/) search and reverse geocoding (OpenStreetMap data)
- Hosted on GitHub Pages
- Built with help from Claude (AI)

To run it locally, open `index.html` in a browser.

## Sources

- U.S. Army Corps of Engineers, CRREL Technical Note TN04-3, Table 1 (modified Stefan equation, from USACE 2002)
- NOAA Great Lakes Environmental Research Laboratory, ice growth from degree-days at 32 nearshore sites
- Minnesota DNR: [ice thickness guidelines](https://www.dnr.state.mn.us/safety/ice/thickness.html), [ice safety gear](https://www.dnr.state.mn.us/safety/ice/ice-safety-gear.html)
- Wisconsin DNR, North Dakota Game and Fish, Maine IF&W, Connecticut DEEP, Colorado Parks and Wildlife ice-safety pages

## Author

Filip Josipović, Biomedical Engineering, Brown University · [GitHub](https://github.com/fjosipov) · [LinkedIn](https://www.linkedin.com/in/filip-josipovi%C4%87-7b0632394/)
