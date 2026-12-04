# Construction Advisor PL

An envelope designer for the Polish technical conditions for buildings (WT 2021), built for architecture students who have to meet a limit before they can argue with it. Polish and English interface (Polish by default).

**[Open the app](https://ncorticos.github.io/construction-advisor-pl/)**

Derived from [Construction Advisor PT](https://github.com/ncorticos/construction-advisor-pt) (v2.63.0): the same pages, layer editor, drawings, cost panels and report export, with the Portuguese regulation (SCE) replaced by the Polish one.

## How a site is read

A site is a **town**, its **voivodeship** and the **IMGW synoptic station** that stands for it (the town's own station where there is one, otherwise the station nearest the voivodeship capital). The station gives:

- the climate zone I–V of the PN-EN 12831-1 national annex and its design outdoor temperature θe (−16 to −24 °C), which the student can override where the zone map puts the site elsewhere;
- the 1991–2020 monthly normals (temperature, precipitation) and heating degree-days, used by the condensation check.

The **indoor temperature class** (ti ≥ 16 °C, 8–16 °C, < 8 °C) selects the WT column that applies.

## What it checks

| Page | Requirement | Source |
|---|---|---|
| Roofs | Uc(max) roof / flat roof / ceiling under unheated attic | WT 2021, Załącznik nr 2, 1.1 |
| Floors | Uc(max) over outside air, over unheated space, between heated storeys; floor on the ground with the ground included | WT 2021; PN-EN ISO 13370 (B′, dt, edge insulation Ψ) |
| External walls | Uc(max); Glaser condensation screening at the coldest month of the station | WT 2021; PN-EN ISO 6946; PN-EN ISO 13788 |
| Internal walls | Uc(max) towards unheated spaces, Δti ≥ 8 K, expansion joints | WT 2021 |
| Windows | Uw(max) by zone and indoor temperature; roof windows; window-area cap A0 ≤ 0.15·Az + 0.03·Aw; declared U under PN-EN 14351-1 | WT 2021, Załącznik nr 2 |
| Solar protections | gc = fC · gG ≤ 0.35 | WT 2021, Załącznik nr 2 |
| Ventilation | Minimum exhaust per room; ventilation heat load at θe | PN-83/B-03430/Az3:2000 |

Every envelope element also carries quantities and a cost: area × unit price read from a Polish price base (Sekocenbud, Intercenbud) or a quotation, with VAT and contingency. Prices are not bundled.

## Limits of this edition — read before teaching with it

- **The WT values were transcribed for teaching and have not been checked against the published text** (Dz.U. 2022 poz. 1225) in this build. Check them, in particular the fC table of the shading devices, which windows the gc requirement covers, and which glazing the A0 rule counts.
- Climate stations and zones come from the Architecture Advisor PL data set (19 IMGW stations). Some cities have no station of their own (Gdańsk reads Łeba).
- Material λ and ρ for several generic materials are inherited from the Portuguese library (LNEC ITE 50 / EN ISO 10456). Use declared values of the specified products in real work.
- The Suppliers directory and producer examples were written without network access to the companies' sites; the link-check workflow tests every address, but product lists must be confirmed.
- The Polish translation is machine-assisted and should be proofread by a Polish speaker.
- Removed from the Portuguese edition because they have no WT counterpart: SCE solar-gain tables (kWh per orientation), the b_ztu reduction coefficient, SCE thermal inertia classes and default door U-values.

## Files

One HTML file plus its photographs (`photos.js` and `photos/`). No build step, no server; nothing is uploaded. A monthly GitHub Action (`.github/workflows/link-check.yml`, also run on pull requests) checks every external link.

## Author

[Nuno Dinis Cortiços](https://ncorticos.github.io/professor-nuno-corticos/) — Lisbon School of Architecture, Universidade de Lisboa. Teaching instrument; not a certified calculation tool and not an energy performance certificate (świadectwo charakterystyki energetycznej).
