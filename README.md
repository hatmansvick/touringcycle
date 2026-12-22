# TouringCycle MVP 0.1

A responsive, installable web app prototype for bicycle touring and bikepacking.

## Run locally
Because browser location, service workers and some APIs require a secure context, the best option is to host this folder on an HTTPS static host (for example GitHub Pages or Netlify). For local testing, run a local web server from this folder:
`python -m http.server 8000`
Then open `http://localhost:8000`.

## Install
- iPhone: open the HTTPS site in Safari, tap Share, then Add to Home Screen.
- Android: open in Chrome and choose Install app / Add to Home Screen.
- Desktop: use the browser's install icon when available.

## Included in this MVP
- BRouter cycling route calculation with touring/cycle-route, very-low-traffic bicycle-friendly, fast-bike and MTB profiles.
- Map overlays for protected cycle tracks, painted/shared bicycle lanes, bicycle streets, signed bicycle routes and potential quiet-road candidates.
- OpenStreetMap map display.
- Bicycle infrastructure overlays: mapped protected cycle tracks, painted/shared bike lanes, bicycle streets, and candidate low-traffic streets.
- Road-segment popups show mapped road name, surface, and speed limit when available.
- Multi-day mileage breakdown.
- Elevation gain estimate from Open-Elevation.
- Overpass search for campsites, drinking water, food shops and bike shops.
- GPX import/export.
- Local trip saving and basic service-worker shell caching.

## Important limitations
This is a working prototype, not a safety-certified navigation product. Routing profile preferences are approximations; the low-traffic profile favors quieter roads and the touring profile considers mapped bicycle routes, but the app cannot guarantee a particular percentage of protected lanes or bicycle-friendly roads. The road overlays show nearby OpenStreetMap-tagged facilities and quiet-road candidates, not a certified safety assessment. Bicycle-lane and bicycle-friendly-road layers are inspection overlays, not yet hard constraints in the route engine. Low-traffic street classes are only candidates and are not a measured traffic-safety score. POI data can be incomplete or stale. Offline caching is best-effort: route calculation, geocoding, elevation and place search require internet; map tiles are cached only after being viewed. Always verify access rights, closures, water, camping rules and route safety. Public APIs may impose rate limits.

## Suggested next development phase
Integrate bicycle infrastructure into route optimization (rather than overlays only), add selectable route waypoints and route editing, route-surface classification, elevation profile chart, daily campsite assignment, offline vector/raster region downloads, turn-by-turn cue sheets, user accounts/cloud sync, and native iOS/Android packaging.


## Route comfort scoring (added)
- Compare Touring, Very Low Traffic and Road/Fast Gravel BRouter profile candidates.
- Sample each candidate and inspect nearby OpenStreetMap way tags for cycle tracks, lanes, bicycle streets, road class and mapped speed limits.
- Display a comparative 0–100 heuristic score, map-tag coverage, infrastructure samples and higher-stress-road samples.
- Optionally replace the current route with the highest-scoring candidate.

Scoring is not a safety rating. It does not include live traffic, traffic volume, crash data, shoulder width, lighting, pavement condition or closures. Nearby-way matching is approximate and OSM coverage varies. Verify route legality and conditions before riding.
