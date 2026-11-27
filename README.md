# Construction Advisor PL

An envelope designer for the Polish technical conditions (WT 2021) — Polish edition (v1.0.0), built for architecture students who have to meet a limit before they can argue with it. It continues the assessment started in [Architecture Advisor PL](https://ncorticos.github.io/architecture-advisor-pl/).

**[Open the app](https://ncorticos.github.io/construction-advisor-pl/)**

A site is a Polish town, its voivodeship and an altitude. The climate is read from the nearest of nineteen IMGW synoptic stations (normals 1991–2020): PN-EN 12831-1 winter zone I–V and design temperature, PN-76/B-03420 summer zone, heating degree-days (base 18 °C), season length and coldest-month mean. A study handed over from Architecture Advisor PL brings the building's coordinates, so the nearest station is used.

The limits are those of the WT (Dz.U. 2022 poz. 1225, Załącznik nr 2, from 1 January 2021), national and the same in every zone:

| Element | U<sub>C(max)</sub>, W/(m²·K) |
|---|---|
| External wall | 0,20 |
| Wall to an unheated space | 0,30 |
| Roof, flat roof, ceiling under an unheated attic, floor over a passage | 0,15 |
| Floor over an unheated basement / crawl space | 0,25 |
| Floor on the ground | 0,30 |
| Window, balcony door | 0,90 |
| Roof window | 1,10 |
| External door | 1,30 |

Summer: g<sub>C</sub> = g · f<sub>C</sub> ≤ 0,35. Methods: PN-EN ISO 6946, 13370, 10077-1, 13788, 10456. Dwelling ventilation: PN-83/B-03430/Az3:2000 exhaust streams.

The interface is in English and Polish (PL switch). Costs are in złoty, net of VAT, with the VAT rate set by the student (8 % within the social housing programme, 23 % standard); unit prices are read from a Polish price base (Sekocenbud, Intercenbud) or a supplier's quote — nothing is bundled. The Suppliers tab lists checked Polish producers and national distributors; gaps are shown, not invented.

### What is kept from the Portuguese edition, and why

Where no Polish text tabulates a step, a method table of the Portuguese Manual SCE is kept for teaching and labelled as such: the b<sub>ztu</sub> reduction coefficient, inertia classes, the shading-device factors and the simplified ventilation worksheet. None of its Portuguese limits are used. The solar figures per orientation are indicative, scaled by latitude. Shading costs are Portuguese estimates converted at 4,25 PLN/EUR, order of magnitude only.

One HTML file plus its photographs (`photos.js`, `photos/`). No build step, no server; nothing is uploaded.

This is a teaching instrument, not a certified calculation and not an energy performance certificate.
