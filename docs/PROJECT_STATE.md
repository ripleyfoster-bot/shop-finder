# Shop Finder: project state

Last updated: 31 December 2026

Current version: 1.4 (shown at the bottom of the Maps screen; `sw.js` cache `shopfinder-5`)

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
- 31 December 2026, iPhone: updated to version 1.2, and Meadowhall opens (screenshot). He could not find it at first, because the main screen does not name the centre

The earlier directions check was on version 1.0. Not yet tested by him: versions 1.3 and 1.4, Meadowhall directions, the version 1.2 fixes to York, walking the first-floor route, the escalators at the south end, my list, GPS, scanning.

## Built, tested by Claude in a desktop browser only
- York (McArthurGlen Designer Outlet York), digitised from the photo: 114 shops, ground and first floors
- Meadowhall, from the outlines in the centre's PDF map dated 20 November 2026: 260 shops and places, lower and upper levels, plus toilets, lifts, car parks and other facilities. All names checked against the printed directory's grid squares: 244 of 260 locations exact, 16 on the line between two squares
- Version 1.2: all routes on both maps complete (17,024 and 97,236)
- Version 1.2, York: both escalators of each pair are shown, the red line ends between them, and the steps say which one to take. The cash machine is at the corner between Luke and Joe Browns
- Version 1.4: the first centre is named McArthurGlen Designer Outlet York on the Maps screen, and York Outlet on its button so both buttons fit
- Version 1.3: each centre has its own button along the top, so switching is one tap. Stairs, escalators and lifts have different symbols, on the map (stairs and escalators) and in the steps (all three)
- Version 1.2: a shop with more than one branch asks which one you are next to
- "Use lifts, not escalators", one route on each kind of case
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
- Renaming, removing and moving a shop

## Assumed
- Each shop's entrance is at the nearest point on the mall to the middle of its unit
- York, south end: the pair is one up and one down. The printed map does not show which side is which
- Meadowhall: each escalator, stair and lift on one level joins the matching symbol on the other. The map does not say so
- Meadowhall: the upper Atrium is reached by the escalator from the lower Atrium. The map shows no other way in, apart from through M&S

## Decisions
- Position comes from "which shop are you next to?". GPS is an optional extra because it is weak indoors
- Distances show as shops passed, because the printed map has no scale. Metres appear once GPS is calibrated
- Units 3, 4-5, 19, 22, 55, 55a, 56, 69, 91, 102, 107 and 130 are on the plan but not in the printed shop list, so they show blank
- Meadowhall shops in The Lanes are placed in that area only, because the map does not show their units
- Left out of Meadowhall because the map shows no route to them: Inter Car Cleaning, and the Red, Yellow and Blue car parks

## Open
1. Does version 1.4 show on Ripley's iPhone, with a button for each centre along the top?
2. At Meadowhall, are the directions right, and do the lifts, stairs and escalators join up as assumed?
3. At York, which side is the UP escalator on at each end?
4. How well does the scanner read a real map photo? Not yet tried
5. Do my list and GPS work on Ripley's iPhone?
