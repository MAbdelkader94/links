# Iowa NFIP Claims: Where the Pluvial Flooding Gap Lives

An interactive map of every recorded NFIP flood insurance claim in Iowa, 1978 to 2026, with one toggle that matters: switch between **all causes**, **pluvial only**, and **fluvial only**.

**Live site:** https://mabdelkader94.github.io/links/

## What this is

About a third of Iowa's NFIP claim dollars come from pluvial flooding (rainfall accumulation that overwhelms drainage and pools on the surface). The regulatory floodplain maps (FIRMs) Iowa relies on map riverine flooding only. The pluvial losses, by construction, do not appear on those maps.

This site visualizes that gap using the public OpenFEMA NFIP claims dataset.

![Iowa NFIP claims choropleth](iowa_nfip_county_choropleth.png)

## At a glance

| Metric | Value |
|---|---|
| Total Iowa NFIP claims | 14,748 |
| Total paid | $355.8 M |
| Pluvial share of dollars | about 35 percent |
| Pluvial claims (cause code 4) | 5,087 |
| Fluvial claims (cause code 2) | 8,097 |
| Paid inside Zone X (outside the SFHA) | $27.4 M |
| Iowa FIRMs delineating pluvial flood extent today | 0 |

## How the pluvial vs fluvial split is computed

Each NFIP claim record carries a `causeOfDamage` code populated by the claims adjuster. From FEMA's official data dictionary for the FimaNfipClaims dataset:

- `2` Stream, river, or lake overflow (fluvial / riverine)
- `4` Accumulation of rainfall or snowmelt (pluvial)

This site treats records with code 4 as pluvial and records with code 2 as fluvial. Other codes (tidal, alluvial fan, earth movement, expedited-process codes) are grouped as "other / unknown" and shown in grey.

### Caveats, stated up front

This is an adjuster checkbox, not a hydrologic classification. In a concurrent event (heavy rain that also raises a river), the adjuster picks one code. Iowa records are clean single-character codes; no record carries both 2 and 4. About 9 percent of Iowa records sit in non-causal or unknown codes and are excluded from the pluvial / fluvial split.

The independent cross-check is Zone X: 711 claims totaling $27.4 M were paid for structures in Zone X, the area outside the mapped Special Flood Hazard Area. Those losses cannot be riverine overflow from a mapped flood source. The pluvial signal in the data is real.

## Data source

OpenFEMA Dataset: FIMA NFIP Redacted Claims, v2.

- Dataset page: https://www.fema.gov/openfema-data-page/fima-nfip-redacted-claims-v2
- API endpoint: https://www.fema.gov/api/open/v2/FimaNfipClaims
- Field dictionary: https://www.fema.gov/api/open/v1/OpenFemaDataSetFields

This repo pulled the full Iowa subset using:

```
GET https://www.fema.gov/api/open/v2/FimaNfipClaims
    ?$filter=state eq 'IA'
    &$top=1000  (paginated to 14,748 records)
```

Pull date: 2026-05-11. The CSV `iowa_nfip_claims_full.csv` in this repo is that snapshot, restricted to fields used in the visualization (35 columns instead of the full ~80).

The county boundary GeoJSON is from the Plotly datasets mirror of the US Census TIGER counties file, filtered to Iowa (state FIPS 19).

## How the map works

The site is a single self-contained `index.html` file. It loads Leaflet and Leaflet.markercluster from CDN, then renders:

- A choropleth of Iowa counties colored by cumulative paid claims (all-cause, pluvial-only, or fluvial-only depending on the toggle).
- Individual claim points (down-sampled to ~6,000 of the 11,822 geocoded records, with every >$50K claim kept). Gold dots are pluvial, deep-blue dots are fluvial, grey is other.
- Hoverable county tooltips with claims and paid totals per cause.
- A sidebar with stats and the top 15 NFIP communities by paid losses.

All county totals and claim data are embedded in the HTML file. No external data fetch beyond the basemap tiles and the Leaflet libraries.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | The interactive map. Open in a browser. |
| `iowa_nfip_county_choropleth.png` | Static side-by-side choropleth (all causes vs pluvial only). |
| `iowa_nfip_claims_full.csv` | Full Iowa NFIP claims snapshot, 14,748 records, 35 fields. |
| `.nojekyll` | Tells GitHub Pages to skip Jekyll processing. |
| `README.md` | This file. |

## How to view locally

Open `index.html` in any modern browser. Internet connection required for the basemap tiles and the Leaflet CDN.

## How this got published

Repository is part of the Iowa Flood Center's FMA FY2024 background work. The visualization is intended to support a Capability and Capacity Building grant submission focused on combined fluvial and pluvial flood data, modeling, and mitigation planning in Iowa NFIP communities.

## License

Data: public domain (FEMA OpenFEMA). Code and visualization: MIT (see LICENSE).

## Acknowledgments

OpenFEMA team for maintaining the public claims dataset and the OpenFemaDataSetFields metadata. Plotly for the public US counties GeoJSON. OpenStreetMap and CartoDB for the basemap.
