# bristol_8km scenario data

Historical export from [the published source revision](https://github.com/SRST-by722/bristol-8km-geometry-preview/tree/83b19d2bbe5d9cc6162625550f88b75dca25a7e3). This scenario is awaiting shared Viewer integration.

Public availability does not grant a new blanket license: retain each source's notices and usage restrictions. Geometry derived from OpenStreetMap is © OpenStreetMap contributors and remains subject to the [Open Database Licence](https://www.openstreetmap.org/copyright).

Environment Agency 2022 LiDAR Composite DTM and First Return DSM (2 m). © Environment Agency copyright and/or database right 2022. All rights reserved. Bristol City Council tree asset records © Bristol City Council. Both are used under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

Bristol geometry and replay preparation are from BoHan and the CANOPY group's Bristol preview. The group's simulation outputs retain their source conditions. Numerical assumptions and historical method credits appear below. The traffic network derives from OSM. Eclipse SUMO 1.28.0 is distributed under EPL 2.0 and uses emission classes based on HBEFA (INFRAS). The procedural sedan is research-group geometry from framework revision 587f3d9. The UAV mesh and scheduled routes are included as presented in Bristol. Refer to the pinned preview for per-asset credits and reuse conditions.

## Verify the snapshot

Run `python3 tools/check_data.py` with Python 3.9 or newer. The catalog gives the immutable snapshot path, stored byte count and manifest hash. Each payload has a scenario-owned route. The source map records conversions and file identities.

## How this scenario was produced

These are imported historical results from the Bristol preview at `d64a4ecb776c85c6cefc8632e114f6b483225c6d`. The inputs, clocks, and assumptions below describe that run. Its records contain no execution of a registered Canopy Method. The closest registered Methods are useful for designing future experiments. The comparison uses [Canopy at 6d0cbfc](https://github.com/CANOPY-WORLD/canopy/tree/6d0cbfc0b7e5a00495a8ef0c1c317c90213976ad/model/src/canopy/models/specs) and the [data contracts at 19250671](https://github.com/CANOPY-WORLD/canopy-scenario-guide/blob/19250671b00faaeb010a25b2fa66d251663e57b8/docs/02-data-contracts.md).

| Historical output | Closest registered Method | Difference that matters when reproducing the result |
| --- | --- | --- |
| City meshes and terrain | geometry.heightfield@1.0.0, geometry.rasterize_glb@1.0.0 | Survey terrain, GIS features and procedural mesh assembly are the inputs here. Rasterizing a retained mesh would produce a separate computational grid. |
| SCALED wind | wind.mac@1.0.0 | Historical SCALED neural surrogate output. No wind.mac run was made. |
| Three flood cases | flood.shallow_water@2.0.0 | Bristol uses the legacy semi-implicit free-surface solver with Manning drag and case-specific sinks and boundaries. The registered implementation calls NN4PDEs AI4SWE Linear. |
| Sunlight | solar.shadow@1.0.0 | Both use horizon and shadow operators. Bristol computes changing solar azimuth and altitude from place and time. The registered adapter takes prescribed directions. The two solar module files have different hashes. |
| Air temperature | temperature.finite_difference_numpy@1.0.0, temperature.finite_difference_torch@1.0.0 | The archived solver evolves one horizontal layer. The registered implementations integrate a 3-D field and use different forcing inputs. |
| Traffic NOx | pollution.traffic_transient@1.0.0, pollution.steady_tracer@1.0.0 | The historical transient run uses a 2-D wind slice, Euro-4 NOx and a prescribed mixing height. The registered traffic example accepts different retained emissions and transport-grid contracts. The steady Method solves a stationary source problem. |
| Road labels, SUMO traffic, UAV schedules | No corresponding Method in the pinned registry | Import the source geometry, records and time axes. Keep label placement and animation in shared presentation code. |

## Geometry, landmarks and road names

The Centre is at 51.454° N, 2.5972° W. EPSG:32630 places it at E 527987.5380737204 m, N 5700390.317169642 m. The source uses local grid coordinates `x = E − E0, y = N − N0, z = h_ODN`. The 8,000 m square comprises 16 × 16 tiles of 500 m. The display rotates the axes to `(x,z,−y)` after subtracting each mesh origin. Source grid north differs from true north by about 0.31°. An ENU import must preserve the offsets and account for grid convergence. The height source is the EA 2022 2 m DTM and first-return DSM. Building and bridge estimates, representative landmark forms and procedurally spaced trees must remain identified as estimates. Building footprints, roads and water are OSM-derived; council tree records and OSM tree features have distinct provenance. See the retained project archive and the release files `ATTRIBUTION.md`, `SOURCE_FREEZE_full_B8.json` and `viewer/manifest.json`.

The offline name index retains OSM names and quantized (0.1 m) anchors. Matching first ranks the name match, then planar distance to the current camera target. Camera-target distances above 2,900, 1,200 and 450 m define four levels. Label budgets, far to near, are 10/14/20/24, or 5/7/10/12 below 600 CSS pixels. Bridge selection samples the model deck. This is display geometry. See `viewer/road-map.mjs`, `road-data.mjs` and `model-decks.mjs` in the pinned release.

## Wind

The Bristol wind field is historical output of the SCALED neural surrogate from Yueyan Li’s group framework at `587f3d9`. The source grid has 4 m cells and flattened terrain. The whole-area display uses 8 m height layers and 16 m pixels. The lowest displayed layer spans 4–12 m above ground. The Malago view retains 4 m cells. There are 60 model steps, with an output every 4 steps. Use the saved step list for each layer. Model steps are not calibrated seconds.

For an encoded component byte R and its level scale, the displayed component is (R−128) × scale / 127. G stores the second horizontal component and B marks solid cells. Keep the scale, mask and step numbers with the output. These results have no Bristol CFD or field-measurement validation. The weights and source code are not distributed. Output metadata are in `web/fields/manifest.json` in the pinned release.

## Flooding

For depth h and bed elevation b in metres, surface elevation is η = b + h. With face depth H in metres and horizontal velocity u in m/s, continuity is ∂η/∂t + ∇·(H u) = R − D, where rain R and drainage D are in m/s. The momentum predictor includes advection, pressure gradient −g∇η and Manning drag −g n² |u|u / H^(4/3). The recorded code solves an implicit surface increment and masks solid faces. Its case files specify the boundary conditions.

- The city rain case starts dry. Fifteen-minute rain blocks of 14.8, 29.6, 74.0, 44.4, 22.2 and 14.8 mm/h give 49.95 mm. The run lasts 3 h. Sewer capacity is 12 mm/h, green infiltration 20 mm/h and Manning n is 0.02 on paved ground and 0.05 on green ground. The grid is 999 × 999 at 8 m.
- The city river case has a one-hour rise to 800 m³/s, a two-hour plateau and a one-hour fall. It has no rainfall or tide. The EA river surface used as bed limits channel capacity.
- Malago uses the rainfall case on 500 × 500 cells at 2 m. Its 1 km subdomain omits catchment inflow. The exported 8-bit depth records centimetres up to 255 cm. Preserve clipping metadata when decoding.

The retained project archive holds the legacy solver and its three case runners. The published parameters and frame lists are in `web/fields/manifest.json`. The scenarios describe illustrative hydrology.

## Sunlight and temperature

For height H(x) in metres, horizontal unit direction d and solar altitude a, the direct beam reaches x when max over ray distances s of [H(x+s d) − s tan a] ≤ H(x). The Bristol solar runner uses NOAA solar position and ASHRAE clear-sky terms. Ground irradiance in W/m² equals the unshadowed direct component DNI·sin(a), plus DHI·SVF, plus 0.2·GHI_open·(1−SVF) on open ground. The direct component is zero in shadow. The 4 m height field uses EA terrain and buildings, with 16 horizon azimuths. The preview samples every 30 min from 05:00 to 21:00 BST on 21 June 2026. Trees did not enter the shadow grid. The solar runner and its source revision are in the retained project archive. The published frames are indexed in `web/fields/manifest.json`.

For air temperature T in °C, the actual 2-D step is ΔT = Δt [−u·∇upwind T + κ∇²T + Q + λ(Tambient−T)]. Δt is in seconds, κ = 1 m²/s, and Q is the local heating/cooling rate converted to °C/s. The defaults include ambient 31.5 °C, inflow 31.8 °C, background and urban heating of 0.08 and 0.30 °C/h, vegetation and shade cooling of 0.28 and 0.18 °C/h, and ambient relaxation of 0.22 per hour. Buildings are held at 30.5 °C and masked in the displayed field. Wind inputs are ten saved steps 20 through 56 at intervals of 4, using the 4–12 m band on 8 m cells. The temperature driver uses 400 model seconds per wind frame. Its scenario is 14:00 BST on 21 June 2026. Published pixel value zero denotes an invalid cell; values 1–255 encode 31.0–32.4 °C. The retained project archive holds the temperature driver, model and run summary; the temperature entry in `web/fields/manifest.json` declares the export.

## Traffic and NOx

SUMO 1.28.0 simulates random passenger-car demand on the OSM network using left-hand traffic and inferred signals. The generator uses seed 42, departures every 0.2 s and a minimum trip distance of 800 m. The export retains five minutes at 1 s after ten minutes of warm-up. Each row contains identity, horizontal coordinates at 0.25 m precision, height at 0.1 m, heading in 0.0001 rad and speed in 0.01 m/s. The retained project archive holds the traffic converter. See the release `web/traffic/manifest.json` for its encoding and demand parameters.

For cell area A (m²) and mixing height H = 10 m, emissions e in mg/s give source S = Σe/(A H) in mg/(m³·s). The recorded upwind transport solves the transient mass balance with face fluxes from the final SCALED slice. Mean open-cell wind speed is rescaled to 2 m/s. Emissions use SUMO's petrol Euro-4 HBEFA4 class. The archived run zeroed 693 invalid emission values, started with clean air and replayed the five-minute traffic loop for 30 minutes with Δt = 5 s at 8 m. Malago uses 4 m cells, Δt = 2.5 s and a 16 m boundary ring supplied by the city solution. The web encoding uses a relative log scale from 1 to 1,000 µg/m³, with clipping. Exposed colour values must keep that limitation. The city and nested transport runners are in the retained project archive. Both published variants are described in `web/fields/manifest.json`.

## UAV replay

The retained MFMU result uses commit `3b0fa7c0bb803aa391371562e521cb20c0a821a6`, seed 20261112, 200 vehicles, 600 synthetic requests and 240 one-minute slots. Travel slots between distinct sites are max(1, ceil(d/900 m)) for straight-line distance d, corresponding to 15 m/s. The exporter verifies ordered service, wait and flight segments per vehicle. The displayed cruise height uses a 60 m clearance above sampled terrain along the line. The saved backend is mean_field, with zero owner decisions consuming mean-field guidance and 600 uniform fail-closed decisions. The trajectory is a replay of those actual choices. See the release `web/uav/uav_replay.json` for the generator revision, segment encoding, and schedule evidence.

## Placement and verification

Keep scenario-specific inputs, parameters, and selected Asset references under `scenario/bristol_8km/`. A future reusable Method belongs under `model/src/`, with its versioned spec in `model/src/canopy/models/specs/`, English method guide under `model/<model>/<method>/README.md`, five lifecycle interfaces and a CPU example. The data repository holds approved immutable payloads, a path/size/SHA-256/route manifest, verification, and a production README linking to the methods. Solver code, raw VTI and a separate presentation renderer stay outside these snapshots. The group has authorised this distribution under the source conditions above. The retained project archive holds the evidence used for local review.
