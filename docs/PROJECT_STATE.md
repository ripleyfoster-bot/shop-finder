# Shop Finder: project state

Last updated: 27 December 2026

## Goal
Photograph a shopping centre's printed map, pull out and categorise the shops, and turn it into an interactive map that guides you to shops of interest, with or without internet.

## Where it lives
| Version | Offline | GPS | Scan a new map |
|---|---|---|---|
| Claude artifact, "Shop Finder" | No | No, Claude blocks it | Yes |
| GitHub Pages, `ripleyfoster-bot/shop-finder` | Yes | Yes | No, paste a map copied from the Claude version |

Both use the same `index.html`. The GitHub copy only adds the manifest and icon tags where the Claude copy has `<!--PWA-->`.

## Tested by Ripley on his own device
- 27 December 2026, iPhone: the GitHub Pages version is live, installs to the Home Screen and opens in aeroplane mode
- 27 December 2026, at the centre: he reported the directions were right. Which route, and how many: Not yet defined

Not yet reported by him: a route that goes up and over the first floor, my list, GPS, scanning.

## Built, tested by Claude in a desktop browser only
- One centre, digitised from the photo: 114 shops, ground and first floors, 7 shop categories plus facilities
- Search, category filters, shops ranked by walking distance
- Setting position by the nearest shop
- Directions by landmark, with left and right turns and floor changes
- My list: guided round starred shops, nearest first
- Pasting in a copied map (tested with made-up data)
- GPS calibration and following, with simulated positions only

## Built, not tested
- Scanning a real photo of another centre
- GPS at a real centre
- "Use lifts, not escalators"
- Renaming, removing and moving a shop

## Assumed
- The printed map shows no ground-floor way through the middle, so some routes go up and over the first floor
- Each shop's entrance is at the nearest point on the mall to the middle of its unit
- Escalators run both ways

## Decisions
- Position comes from "which shop are you next to?". GPS is an optional extra because it is weak indoors
- Distances show as shops passed, because the printed map has no scale. Metres appear once GPS is calibrated
- Units 3, 4-5, 19, 22, 55, 55a, 56, 69, 91, 102, 107 and 130 are on the plan but not in the printed shop list, so they show blank

## Open
1. Walk a route that crosses the middle, such as Hallmark to Calvin Klein, and check the first-floor crossing
2. Is there a ground-floor cut-through?
3. Scan a second centre's map
4. Show a version number in the app, so it is clear which build a phone is running
