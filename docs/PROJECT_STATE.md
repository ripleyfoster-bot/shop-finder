# Shop Finder: project state

Last updated: 27 December 2026

Current version: 1.1 (shown at the bottom of the Maps screen; `sw.js` cache `shopfinder-2`)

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
- 27 December 2026, at the centre: there is no ground-floor way through the middle, as the printed map shows. Crossing means going up and over the first floor, or round the ends
- 27 December 2026, iPhone: the installed app updated itself from 1.0 to 1.1
- 27 December 2026, iPhone, version 1.1: the route via the first floor displays correctly (Luke to UGG, with screenshots). Seen on screen only: he did not walk it or use the escalators
- 27 December 2026, at the centre: he reported both an up and a down escalator, with a photo of the north end beside UGG. The south end, near Caffe Valeria: Not yet defined

The earlier directions check was on version 1.0. Not yet tested by him: walking the first-floor route, the escalators at the south end, my list, GPS, scanning.

## Built, tested by Claude in a desktop browser only
- One centre, digitised from the photo: 114 shops, ground and first floors, 7 shop categories plus facilities
- Search, category filters, shops ranked by walking distance
- Setting position by the nearest shop
- Directions by landmark, with left and right turns and floor changes
- My list: guided round starred shops, nearest first
- Version 1.1 wording fixes: the start shop is always the one he picked, and stepping on or off an escalator is no longer called a turn. Checked on all 14,592 shop-to-shop and shop-to-facility routes
- Pasting in a copied map (tested with made-up data)
- GPS calibration and following, with simulated positions only

## Built, not tested
- Scanning a real photo of another centre
- GPS at a real centre
- "Use lifts, not escalators"
- Renaming, removing and moving a shop

## Assumed
- Each shop's entrance is at the nearest point on the mall to the middle of its unit
- The south end's pair is one up and one down. The printed map shows two escalators at each end, one either side of the middle, but not which way they run

## Decisions
- Position comes from "which shop are you next to?". GPS is an optional extra because it is weak indoors
- Distances show as shops passed, because the printed map has no scale. Metres appear once GPS is calibrated
- Units 3, 4-5, 19, 22, 55, 55a, 56, 69, 91, 102, 107 and 130 are on the plan but not in the printed shop list, so they show blank

## Open
1. NEXT JOB: escalators. The app only knows the left-hand (west) escalator of each pair, so the red line can lead to the one running the wrong way. Which side goes up at each end: Not yet defined. If it stays unknown, show both and have the directions say "take the up escalator"
2. NEXT JOB, same update: the cash machine marker sits in the open area. The printed map points to the corner between Luke (49) and Joe Browns (50)
3. Then: scan a real map photo in the Claude version, starting with this centre's, because there is a checked copy to compare against
4. On the next visit: walk a route over the first floor and confirm it
5. Not tried by Ripley: my list, GPS
