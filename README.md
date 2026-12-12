# ParkWise NYC curb data

Processed nightly from NYC Open Data (NYC DOT parking signs, DEP hydrants, DOT ParkNYC
meters, DOT street centerlines and the alternate-side parking calendar) for the
ParkWise NYC app. Rebuilt automatically; do not edit by hand.

Tiles: `v1/tiles/{tx}_{ty}.json` on a 1,500 ft NY State Plane grid. Index: `v1/meta.json`.
Posted signs always take precedence over this data.
