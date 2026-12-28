# Case-study data: robust humanitarian facility location and multimodal routing, coastal Odisha

Raw data and processed model inputs for the case study.

**Start with `Model_input_data.xlsx`.** It contains every model input in one workbook. The `Data_flow` sheet traces each input from its raw source, the `Parameters` sheet lists every parameter value used in the case study with its source, and `Scenarios_Table5` lists the scenario levels.

## Folder structure

| Folder | Contents |
|---|---|
| `1_Raw_data/A_Census_2011_village_population` | Census 2011 Primary Census Abstract (PCA-TV) for Baleshwar, Bhadrak, Kendrapara, Jagatsinghapur and Puri, as downloaded from the Census NADA portal; the A-1 sub-district table. |
| `1_Raw_data/B_Village_coordinates_DataMeet` | Village centroids extracted from the DataMeet `indian_village_boundaries` GeoJSON (Odisha), and the attribute table that maps 2001 to 2011 census codes. |
| `1_Raw_data/C_Flood_extent_Amphan_HDX` | HDX Cyclone Amphan detected-water raster (20-31 May 2020), zipped GeoTIFF with its metadata. |
| `1_Raw_data/D_Shelters_and_depots_OSDMA` | The OSDMA shelter list (`Case study model_input_final.xlsx`: 438 shelters), shelters per sub-district (`odisha_data.xlsx`), the geocoded sub-district table and the manual geocoding overrides. |
| `1_Raw_data/E_Disaster_records_2010-2025` | `SOURCES.md` (the documents behind the 45-event record, with links and page references) and `CONFLICTS.md` (how conflicting figures were resolved). The documents themselves are available from the publishers listed there. |
| `2_Processed_model_inputs` | The files the model reads (marked `MODEL_INPUT`), the intermediate selection steps, and the build logs. |
| `2_Processed_model_inputs/a_village_selection` | Step 1: 8,790 census villages. Step 2: 7,946 with coordinates. Step 3: flood exposure. Step 4: the 180 most exposed. Step 5: the 180 with demand parameters. |
| `2_Processed_model_inputs/b_facilities` | 438 geocoded shelters, the 35 LDC candidate sites, the 39 PDC candidates, the 3 original state warehouses. |
| `2_Processed_model_inputs/c_flood_and_access` | Flood statistics and road cuts; road-network snapping report. |
| `2_Processed_model_inputs/d_calibration` | The 45 events, the evacuation timing series, the chi/psi archetypes and the emergency-care evidence. |
| `2_Processed_model_inputs/f_scenario_events` | The event sets D of scenarios S1-S9: each event's archetype, extent, intensity, budgets and villages, with the flooded and boat-only villages; and, per event and village, the exact demand values the model uses (chi0, chi_hat, secondary wave s, psi0, psi_hat). |
| `2_Processed_model_inputs/e_distances_km` | Road distances village-village (54 x 54), LDC-village (35 x 54) and PDC-LDC (39 x 35), as CSV and as a NumPy `.npz` file. |

## How the model data were formed

1. **Villages.** The PCA-TV files give 8,790 inhabited villages in the five districts; their district totals match Census 2011 exactly. Joining the DataMeet centroids (keyed on 2001 codes, mapped to 2011 codes) gives 7,946 villages with both population and coordinates. Checked against the sub-district anchors, the centroids are within a median 6.9 km; 19 outliers beyond 30 km were dropped.
2. **Flood exposure and selection.** For each village, exposure is the share of detected-water pixels in the Amphan raster within 1 km of the centroid. Each district receives a quota proportional to its number of inhabited villages, and within a district the most exposed villages are taken first. This gives 180 villages; the same rule with a smaller quota gives the **54 villages used in the case study (population 41,733)**.
3. **Road network and access.** Road distances come from the OpenStreetMap drivable network; non-road legs are Euclidean. A road edge is cut where at least two consecutive 100 m samples lie in detected water (about 200 m of standing water); bridges are excluded. A village with no remaining road path to any shelter site is "cut off". Of the 54 villages, 41 are cut off.
4. **Shelters, LDCs and PDCs.** The OSDMA list has 438 shelter buildings. Shelters in the same sub-district within 5 km of one another form one candidate site, giving 35 LDC sites with 1 to 39 shelter units each. The PDC candidates are the three state warehouses (Bhubaneswar, Cuttack, Paradeep Port) and 36 block headquarters, 39 in all.
5. **Relief demand (psi).** Each event's affected population is allocated to its districts by Census-2011 population weight. The nominal share psi0 per district is the median over events (0.083-0.178), and the intensity-5 target is the record maximum.
6. **Evacuation demand (chi), two tiers.** Road-accessible villages need emergency-care transfers: the median over the five events with medical-transfer figures is 0.012% of the affected, and the record maximum is 0.108% (Dana 2024). Cut-off villages need assisted evacuation: the SRC "persons rescued" series is 1-5% of the affected, giving a nominal 1.4% and a maximum of 5%.
7. **Dependence rho.** Of the 45 events, 25 (2011-2024, with both duration and affected population recorded) enter the calibration: 18 floods and 10 cyclones, 3 counted in both. The Spearman rank correlation over the 18 floods is 0.34 (95% bootstrap interval -0.10 to 0.66); the `Events_45` sheet marks which events are in each set. The corresponding values are -0.071 for the cyclones and -0.134 for all 25 events.
8. **Scenario events.** Each scenario contains events of two archetypes (coastal surge, riverine flood) at two severities (I and I-1) and two extents. The core extent covers villages with at least 40% of the 1 km footprint under water or cut off by road; the extended extent covers the whole archetype. S1, S5 and S9 (intensity 1) have 4 events and the others 8, each affecting 4-50 villages.
9. **Secondary wave.** Over the ten events with dated evacuation counts, the median share of evacuations recorded after the impact phase is p = 0.198.

## Notes

- **Modelling choices.** These values are modelling choices, not measurements: relief units per person per day (vartheta = 3), LDC relief capacity (1,600 units per day per shelter unit, 8,000 over five days), PDC capacity (750,000 units per horizon at the state warehouses, 100,000 at block headquarters) and the truck first-echelon cost (0.4 per unit-km).
- **Evacuation time series.** Dated counts come from SRC releases where these could be read, and otherwise from humanitarian and press reports. For the August 2022 flood, the SRC releases of 17 and 19-22 August were not used; the 22 August figures are taken from ACAPS, which cites the SRC. For Cyclone Dana (2024), the series uses humanitarian and press reports.
- **Three state warehouses.** `PDC_3_state_warehouses_original.csv` is an intermediate file. The model uses `PDC_candidates_39_MODEL_INPUT.csv`.
- **Not stored here.** The DataMeet village-boundary GeoJSON (about 150 MB) is available from https://github.com/datameet/indian_village_boundaries. The OpenStreetMap graph was downloaded with osmnx; the resulting distance matrices are included.

## Data sources

Census of India 2011 (Primary Census Abstract); DataMeet; Humanitarian Data Exchange (Cyclone Amphan detected flood water); Odisha State Disaster Management Authority; Special Relief Commissioner, Odisha; India Meteorological Department (RSMC New Delhi); OpenStreetMap contributors. Each source keeps its own terms of use.
