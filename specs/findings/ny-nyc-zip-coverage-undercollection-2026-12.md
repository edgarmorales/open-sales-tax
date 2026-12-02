# Finding: NYC ZIPs outside the hand list miss the 4.5% city tax

**Date:** 2026-12-02 (surfaced by a downstream storefront's shipping quote
on preview)
**State:** New York (non-SST, self-seeded module `ny_data.py`)
**Status:** RESOLVED in repo 2026-12-02. The live engine needs an
`data load -s NY` reload to pick it up.
**Severity:** High. 31 NYC ZIPs under-collected by 4.5 percentage points
(4.375% instead of 8.875%), and 124 more NYC ZIPs had no binding at all
(0%).

## Symptoms

| ZIP | Place | Engine (before) | Correct |
|---|---|---|---|
| 11424 | Kew Gardens, Queens | 4.375%: state + MCTD + Queens County | 8.875% |
| 11375 | Forest Hills, Queens | 8.875%, labelled **New York County** | 8.875%, Queens County |
| 10008 | Manhattan PO boxes | 0%, no jurisdictions | 8.875% |

## Root cause

`NewYork.parse_boundaries` bound the "New York City" city authority
only to the ZIP tuple in `NY_CITIES["New York City"]`, a hand-curated
list of 180 ZIPs. Census ZCTA places 211 ZIPs in the five borough
counties (210 wholly, plus 10470, which is mostly in the Bronx), so 31
Census ZIPs were missing from the hand list (11424, 11430 JFK, 11439, 11451, 11359, 11109,
10199 and 24 Manhattan building ZIPs such as 10110 and 10119). Those
ZIPs still got state + borough county (0%) + MCTD from the ZCTA pass,
which made the error look plausible: 4.375%.

USPS-only ZIPs (PO-box, unique-business and retired building ZIPs) are
not in Census ZCTA at all, so 124 NYC ZIPs had no binding.

Separately, the NYC entry's single parent county "New York County" was
passed as the `preferred` city-anchor county to `choose_county_name`.
Every hand-listed ZIP in Queens, Brooklyn, the Bronx or Staten Island
was therefore bound to New York County. The rate was unaffected
(every borough is 0%), but the county label was wrong.

## Fix

- `NYC_BOROUGH_COUNTIES`: any ZIP whose chosen county is a borough gets
  the NYC city row. NYC coverage now comes from the county, not from a
  list that can drift.
- NYC is no longer a city anchor, so each ZIP keeps its Census borough.
- `NYC_USPS_ONLY_ZIPS`: 124 NYC ZIPs absent from Census, mapped to their
  borough, from the USPS ZIP database as packaged by the `zipcodes`
  project. **11002** (Floral Park PO boxes) is deliberately left out:
  the source says Queens, but the post office is in Nassau.
- The hand ZIP tuple stays as a regression sample; a test asserts
  every ZIP in it is still bound to NYC.

Diffing the old and new boundary output over every NY ZIP: only NYC ZIPs
change. 31 go from 4.375% to 8.875%, 124 go from unbound to 8.875%, and
136 keep 8.875% with a corrected county. No ZIP's rate goes down, and no
ZIP outside the five boroughs changes.

## Known limitation: ZIPs that cross the city line

Four Census ZIPs straddle NYC and a neighbouring county. Land-area
majority (the existing rule) puts all four outside NYC:

| ZIP | Bound to | Combined | NYC part |
|---|---|---|---|
| 11001 Floral Park | Nassau | 8.625% | small Queens sliver |
| 11040 New Hyde Park | Nassau | 8.625% | Queens (Glen Oaks / New Hyde Park side) |
| 10550 Mount Vernon | Westchester | 8.375% | small Bronx sliver |
| 10803 Pelham | Westchester | 8.375% | small Bronx sliver |

An address on the NYC side of these ZIPs is under-collected by 0.25 to
0.5 points. A ZIP5 lookup cannot fix that. It needs ZIP+4 or address
geocoding.
