# Data for: Safer, Faster, Farther: Evidence from Montreal's Bike Lane Network

Hugo Cordeau.

This repository holds the data used in the paper. The **raw** files are as obtained from their sources. The **clean** files are the files the analysis reads. Each file is described below with its source, its licence and the part of the paper that uses it.

## What is not here, and why

| Not included | Why | How to get it |
|---|---|---|
| Construction and upgrade years of bike lane segments | Obtained from the City of Montreal under a data-sharing agreement that does not allow redistribution. Files built from these years are left out too: station-to-lane distances by year, lane kilometres by borough and year, and lane kilometres by dissemination area and year. | Request them from the City of Montreal. The location and type of every lane are public (`raw/bike_network_public/`, `clean/corridors/`). Only the years are restricted. |
| ARTM origin-destination survey | Available to researchers under agreement with the ARTM. The paper uses only published modal shares (cycling was 2.1% of trips in 2018 and 4.1% in 2023), not the microdata. | ARTM publications, or the ARTM for the microdata. |
| BIXI trip files | Public, but about 4.5 GB. | BIXI Montréal open data, <https://bixi.com/en/open-data/>. `raw/bixi/BIXI_trip_files.csv` lists every file used, with its size in MB and its number of rows. |
| Code | The bike lane opening years cannot be shared, and the analysis scripts read the lane file with the restricted years throughout, for the years or for the corridor lines. Without it the code cannot run, so it is of little use on its own. The clean files below are the files the regressions read, and each description says how the file was built. | - |

No file in this repository contains a lane construction or upgrade year, or a variable built from one. The only treatment timing in the clean files is the opening of the Express Bike Network axes (Saint-Denis and Bellechasse) in 2020. That opening date is public.

## What the repository supports

**Can be rebuilt from this repository**, together with the public BIXI trip files where noted:
- Section 3, Table 1. The table averages over census tracts that intersect a 200 m buffer around the lines in `clean/corridors/`. For de Maisonneuve it keeps only the part of the line west of longitude -73.5857 (avenue Atwater): 5.4 km and 11 tracts. Census rows are matched on the whole tract number (`4620` followed by three digits), so split tracts such as 0065.02 drop out. For Saint-Denis and Bellechasse the table used the full axes, before the 500 m cuts described below, so the deposited lines give its values within 3%.
- Section 5: collisions and the collision rate over time. The BIXI trip counts it uses are in `clean/safety/`.
- Section 6: speed and distance; bike share ridership, the event study and the Rachel and Parc spillovers; subway ridership (the triple difference and the November season break).
- Appendix B: bike share ridership, member share and network growth (needs the BIXI trip files).
- Appendix C: the collision rate per counted passage, speed by origin and destination axis, ridership with dissemination-area fixed effects, the change in arrivals by census tract, and the subway event study.

**Needs the restricted bike lane years.** The outcomes are in this repository but the lane variables are not:
- Section 4: ridership and distance to the nearest (protected) lane.
- Section 5: the borough-year regressions of collisions on lane kilometres and the fixed-effects ladder.
- Appendix C.1: their log, log-log and Poisson variants, and the lane kilometres by borough figures.
- Appendix A: bike share station siting.
- Appendix B: cumulative construction and upgrades of the network.

## Folder layout

```
                                                                                     size
raw/                      files as obtained (see Notes for the few changes)        152 MB
  bixi/                   list of BIXI trip files used (files not included)         <1 MB
  subway_stm/             daily subway entries from the STM                          9 MB
  collisions_saaq/        SAAQ road accident reports, Montreal, 2011-2022           49 MB
  collisions_montreal/    City of Montreal geocoded collisions, 2012-2021           68 MB
  bike_counters/          City of Montreal bicycle counters, 2019 and 2022          11 MB
  bike_network_public/    public bike network and Express Bike Network layers        8 MB
  weather/                ECCC daily weather, Montreal McTavish station             <1 MB
  boundaries/             census tracts and dissemination areas (2016), boroughs     7 MB
clean/                    files built by the author and read by the analysis       164 MB
  corridors/              the treated, control and spillover corridor lines         <1 MB
  corridor_panel/         station-day bike share trips near each corridor           11 MB
  trips/                  trip-level samples for the speed and distance results    117 MB
  stations/               station-day trips, station lists, census crosswalk        25 MB
  subway/                 daily entries by station, 2013-2023, station locations    10 MB
  safety/                 exposure measures for the collision rates                 <1 MB
  census/                 census tract profiles, 2016 and 2021                      <1 MB
```

In all 316 MB. GitHub's *Code > Download ZIP* gives the whole repository as one ZIP file of about 170 MB.

Files over 40 MB are gzipped (`.csv.gz`). pandas reads them directly. In R, use `read.csv(gzfile(path))` or `readr::read_csv(path)`; `data.table::fread` needs the `R.utils` package. In Stata, decompress them first (for example with 7-Zip or `gzip -d`).

## Raw files

| File | Content | Source and licence | Used in |
|---|---|---|---|
| `bixi/BIXI_trip_files.csv` | The BIXI files used: monthly trip files 2014-2019 and 2022, annual files 2020-2021, the 2023 archive with its members, and the station lists. Columns: year, the archive that holds the year on bixi.com today, file, archive member, size in MB, data rows. | BIXI Montréal, <https://bixi.com/en/open-data/>. Licence CC BY 4.0, as stated on the City of Montreal portal record, <https://donnees.montreal.ca/dataset/bixi-historique-des-deplacements> | All bike share results |
| `subway_stm/STM_entries_2013-01_to_2023-02.csv` | Daily entries by metro station, 1 January 2013 to 28 February 2023 (the paper uses it through 2022). Columns: Date, Station, Entrants. | Société de transport de Montréal (STM), obtained through an access-to-information request | Section 6.3; Appendix A; Appendix C.4 |
| `subway_stm/STM_entries_2023.csv` | Daily entries by metro station for 2023. Same columns. | Same | Same |
| `collisions_saaq/collisions_montreal_saaq_YYYY.csv` | Police-reported road accidents in Montreal, one file per year, 2011-2022, with the SAAQ documentation (PDF). | SAAQ, *Rapports d'accident*, Données Québec, <https://www.donneesquebec.ca/recherche/dataset/rapports-d-accident>, CC BY 4.0 | Section 5; Appendix C.1 |
| `collisions_montreal/collisions_montreal_portail_YYYY.csv` | Geocoded collisions on the Island of Montreal, one file per year, 2012-2021, with the City's data dictionary (PDF). Coordinates allow assignment to boroughs. | City of Montreal, *Collisions routières*, <https://donnees.montreal.ca/dataset/collisions-routieres>, CC BY 4.0 | Section 5 (borough-year collision counts) |
| `bike_counters/comptage_velo_2019.csv.gz`, `comptage_velo_2022.csv.gz` | Passages by counter and 15-minute interval. Columns: date, heure, id_compteur, longitude, latitude, nb_passages. | City of Montreal, *Compteurs cyclistes permanents*, <https://donnees.montreal.ca/dataset/cyclistes>, CC BY 4.0 | Appendix C.1 |
| `bike_network_public/reseau_cyclable.geojson.json` | Bike network segments with type, protection and borough, and their data dictionary (PDF). No construction or upgrade dates. Downloaded 2 March 2023. The layer has no street names; join `ID_TRC` to the City street network (*Géobase*) to get them. | City of Montreal, *Réseau cyclable*, <https://donnees.montreal.ca/dataset/pistes-cyclables>, CC BY 4.0 | Public counterpart of the lane file: location and type of every lane |
| `bike_network_public/reseau-express-velo.geojson.json` | Express Bike Network (REV) segments with axis names. No dates. Downloaded 2 March 2023. | City of Montreal, *Réseau express vélo (REV)*, <https://donnees.montreal.ca/dataset/reseau-express-velo>, CC BY 4.0 | Treated subway stations (Section 6.3) |
| `weather/climate-daily_2014_2023.csv` | Daily temperature and precipitation, station MCTAVISH (climate ID 7024745), 2014-2023. | Environment and Climate Change Canada, *Daily Climate Observations*, via <https://api.weather.gc.ca/collections/climate-daily>, Open Government Licence - Canada | Section 6.3 (the subway sample keeps days with weather records) |
| `boundaries/shapefile_Tract_GMA.*` | 2016 census tract boundaries, Montreal census metropolitan area (970 tracts). | Statistics Canada, Census Tract Boundary File, 2016 Census, Statistics Canada Open Licence | Assignment of stations and trips to tracts; tract areas |
| `boundaries/shapefile_DA_GMA.gpkg` | 2016 dissemination area boundaries of the census divisions of Montréal, Laval and Longueuil (4,531 areas, in 705 of the 970 tracts). | Statistics Canada, Dissemination Area Boundary File, 2016 Census, Statistics Canada Open Licence | Section 4 (DA fixed effects); Appendix A; Appendix C.3 |
| `boundaries/limites-administratives-agglomeration.*` | Limits of the 34 boroughs and municipalities of the Montreal agglomeration. | City of Montreal, *Limites administratives de l'agglomération de Montréal*, <https://donnees.montreal.ca/dataset/limites-administratives-agglomeration>, CC BY 4.0 | Section 5; Appendix B; Appendix C.3 |

## Clean files

| File | Content | Built from | Used in |
|---|---|---|---|
| `corridors/corridor_lines.gpkg` | One line per corridor, as used in the corridor panel and the trip samples, with its length in km. No segment identifiers, project names or dates. | Saint-Denis, Bellechasse, de Maisonneuve and Rachel: segments of the City's bike network. Every segment is in `raw/bike_network_public/reseau_cyclable.geojson.json` (same `ID_CYCL`, within about 1 m). Parc: the City street network, *Géobase - réseau routier*, <https://donnees.montreal.ca/dataset/geobase>, CC BY 4.0. | Section 3; Section 6; Appendix C.3 (corridor overlay) |
| `corridor_panel/Street_Controls_Treatments.csv.gz` | Daily arrivals and departures at each bike share station within 300 or 500 m of each corridor, 2014-2023. 1,442,044 rows, one per station-day, corridor and buffer (714,912 distinct station-days). | BIXI trips and stations; 2016 census tracts; `corridors/` | Section 6.2; Appendix C.3 |
| `trips/Reg_Dist_2019.csv.gz`, `Reg_Dist_2022.csv.gz` | Trips starting within 500 m of the treated or control corridors (4,755,071 rows). | BIXI trips and stations; 2016 census tracts; `corridors/` | Section 6.1 (distance) |
| `trips/Reg_Speed_Dist_2019.csv.gz`, `Reg_Speed_Dist_2022.csv.gz` | Trips between corridors (2,861,295 rows). | Same | Section 6.1 (speed); Appendix C.2 |
| `stations/Station_Daily_Trips_2014_2022.csv` | Daily departures and arrivals at every bike share station, 2014-2022 (1,060,045 station-days). | BIXI trips | Section 4 (outcome); Appendix A (past ridership) |
| `stations/Agglo_CTNAME_DAUIB_DAUID_pk_YEAR.csv` | Station-year to 2016 census tract, dissemination area and dissemination block, 2014-2022. | BIXI stations; 2016 boundaries | Appendix C.3 |
| `stations/Bixi_YYYY_original_stations_names.csv` | Station code, name and coordinates by year, 2014-2023. In 2023 there is no station code: `pk` is `latitude_longitude` and the name column is `station_name`. | BIXI stations | Station locations |
| `stations/Bixi_CTUID_data_2019.gpkg`, `Bixi_CTUID_data_2022.gpkg` | Departures and arrivals by census tract and weekday or weekend. The geometry is the set of station points in the tract; join to `raw/boundaries/shapefile_Tract_GMA` on `CTUID` for the tract polygons. 2019 covers April-October (the 2019 files used end on 31 October), 2022 April-November. | BIXI trips; 2016 census tracts | Appendix C.3 (change in arrivals by tract) |
| `subway/Subway_STM_2013_2023.csv` | Daily entries by metro station, 2013-2023 (68 stations, 272,409 station-days): the first STM file through 2022 and the 2023 file, appended, with station names harmonized. | `raw/subway_stm/` | Section 6.3; Appendix A; Appendix C.4 |
| `subway/stm_subway_normalized_names.*` | Metro station locations: 152 stop points (station entrances) of the 68 stations. `stndrd_` matches `Station` in the entries file. Added by the author: `color` (line) and `distance` (to the next station on the line, in metres, stored as text: most values are written like `844.29`, some like `1 090,60 m`; empty at the terminus). The .dbf is Latin-1 encoded. | STM, *Tracés des lignes de bus et de métro*, stops layer (`loc_type` 2), <https://www.donneesquebec.ca/recherche/dataset/vmtl-stm-traces-des-lignes-de-bus-et-de-metro>, CC BY 4.0 | Section 6.3; Appendix A |
| `safety/bixi_trips_april_october.csv` | BIXI trips from April to October, by year, 2014-2023: the denominator of the bike share collision rate. | BIXI trip files | Section 5 |
| `safety/diagnostic_compteurs.csv` | Coverage of each counter in 2019 and 2022: days present, share of active days in May-October, longest run of zero days, median daily passages, and `fiable` (reliable). The 13 counters reliable in both years form the balanced panel. | `raw/bike_counters/` | Appendix C.1 |
| `census/reformatted_MTL_CTs_2016.csv`, `reformatted_MTL_CTs_2021.csv` | Census tract profiles of the Montreal metropolitan area (population, density, land area, incomes). | Statistics Canada, Census Profile, 2016 and 2021 | Section 3 (2021); Appendix A (2016) |

## Variables in the main clean files

**`corridor_lines.gpkg`**: `corridor`, `length_km`, line geometry (WGS 84).
- `Denis`: the Saint-Denis / Berri / Lajeunesse Express Bike Network axis, treated.
- `Bellechasse`: Express Bike Network axis, treated.
- `Maisonneuve`: the de Maisonneuve lane, control.
- `Rachel`: spillover test.
- `Parc_Spillover`: the southern stretch of avenue du Parc, in Ville-Marie and Le Plateau-Mont-Royal, used as the Parc spillover test in the paper.
- Use the `ID` column of the panel for corridor membership. Redrawn buffers come close but not exactly: `sf::st_buffer` on these dissolved lines returns every panel station plus up to 7 other stations per corridor and year, up to about 35 m outside the buffer; a test on exact distance adds none and drops one or two panel stations per corridor and year, at most 2.5 m beyond the edge.
- Where Saint-Denis and Bellechasse run within 500 m of each other, those segments are dropped from both. The same rule removes from Rachel the segments within 500 m of Saint-Denis.

**`Street_Controls_Treatments.csv.gz`**
- First column (unnamed): row number.
- `Year`, `Month`, `Day`. The season runs April-November. The 2019 files used end on 31 October, although BIXI's 2019 season ran to 15 November.
- 2023 differs:
  - the season runs April-December, plus 135 rows dated 1 January that are trips from the evening of 31 December;
  - its dates are in UTC, so trips after 8 pm (7 pm in winter) are dated the next day;
  - 9,117 rows belong to 4,556 groups of identical rows (4,551 pairs and 5 triples), from stations that share coordinates in the 2023 station list; dropping duplicates removes 4,561 rows.
- `Weekday`: 1 for Monday to Friday, 0 for the weekend.
- `pk`: BIXI station code. The 2023 open data have no station codes, so in 2023 `pk` is `latitude_longitude`.
- `CTNAME`: 2016 census tract name (read it as text: `0134.00`).
- `Arrival`, `Departure`: trips ending and starting at the station that day. A station-day appears only if it has at least one departure and one arrival.
- `N_station`: number of bike share stations in the census tract that year. Divided by the tract area in km² (`sf::st_area` on the projected polygons of `raw/boundaries/shapefile_Tract_GMA` after `st_make_valid`, joined on `CTNAME`), it gives the station density control.
- `ID`: corridor and buffer, `Bixi_<corridor>_<metres>`, for the corridors above; the Parc spillover stretch is `Bixi_Parc_<metres>_Spillover`. A station belongs to a corridor if it lies within the buffer around the corridor line. A station near two corridors appears under both.
- `Buffer`: 300 or 500 metres.
- There is no treatment column. Treatment is set row by row: it equals 1 when `ID` is `Bixi_Denis_<metres>` or `Bixi_Bellechasse_<metres>` and `Year` is 2020 or later; the control rows have `ID` `Bixi_Maisonneuve_<metres>` at the same buffer. A station inside two buffers enters once per buffer: at 500 m, 7 stations (3,330 station-days) enter as both treated and control, and 5,275 station-days near both axes enter the joint regression twice. There is no such overlap at 300 m.
- Ridership regressions (Section 6.2, Appendix C.3): the outcome is log((`Arrival` + `Departure`) / 2). They use every year in the file, 2014-2023, with the 2023 rows as they are. Rows whose `CTNAME` never appears in the file in 2014-2020 are dropped first (5,213 rows). Fixed effects: `CTNAME` and year × month. Controls: `Weekday` and station density. Standard errors are clustered by corridor × year-month × weekday. No weights. With these rules the joint regression gives 0.281 (0.022) on 285,853 rows at 300 m and 0.218 (0.022) on 428,046 rows at 500 m. The spillover table uses the `Bixi_Rachel_<metres>` and `Bixi_Parc_<metres>_Spillover` rows against `Bixi_Maisonneuve_<metres>`, with the same rules and no further station exclusion.
- Event study (Section 6.2): `did::att_gt` (Callaway and Sant'Anna) on repeated cross-sections (`panel = FALSE`) of station-year × weekday cells at 300 m, with trips per day (weekday cells divided by 5, weekend cells by 2). Saint-Denis and Bellechasse stations are treated in 2020 and de Maisonneuve stations are never treated; base year 2019 (`base_period = "universal"`); covariates `Weekday` and station density; the census tract is the unit identifier.
- Dissemination-area version (Appendix C.3): `DAUID` comes from `stations/Agglo_CTNAME_DAUIB_DAUID_pk_YEAR.csv`, joined on `pk` and `Year`, and replaces the tract fixed effect; density stays at the tract level. The crosswalk stops in 2022, so that version covers 2014-2022.
- The "2023 ridership" row of the ridership tables is the 2023 sum of (`Arrival` + `Departure`) / 2 over the buffer's station-days.

**`Reg_Dist_YYYY.csv.gz`** and **`Reg_Speed_Dist_YYYY.csv.gz`**
- The two years are 2019 and 2022, the seasons just before and just after the pandemic years (2020-2021). The 2019 files cover April-October; the 2022 files cover April-August.
- Trips are kept if their speed is between 1 and 30 km/h, they cover at least 100 m, and their origin-destination census tract pair was also observed in 2019.
- Each row is a trip and a corridor (or corridor pair), so a trip near two corridors appears once under each.
- `ID`: corridor of the trip. In `Reg_Dist`, the corridor near the origin (`Denis`, `Bellechasse`, `Maisonneuve`). In `Reg_Speed_Dist`, the origin and destination corridors (`Denis_Denis`, `Denis_Bellechasse`, `Bellechasse_Denis`, `Bellechasse_Bellechasse`, `Denis_Rachel`, `Rachel_Denis`, `Maisonneuve_Maisonneuve`).
- `distance_km`: straight-line distance between the origin and destination stations.
- `Speed`: `distance_km` divided by trip duration, in km/h.
- `CTNAME_O`, `CTNAME_D`, `CTNAME_O_D`: 2016 census tracts of the origin and the destination, and the pair.
- `Year`, `Month`, `Day`, `Hour`, `Weekday`: start of the trip.
- `Post`: 1 in 2022.
- `Treatment`: 1 for trips on the treated axes in 2022. In `Reg_Speed_Dist` this includes the Saint-Denis-Rachel pairs; `Treatment_Denis` and `Treatment_Bellechasse` mark the own-axis pairs (`Denis_Denis`, `Bellechasse_Bellechasse`), and `Treatment_<origin>_<destination>` marks each other pair.
- `Cluster_Variable`: the cell corridor × month × year × weekday × hour, used to cluster standard errors in the code. `Hour_ID` (speed file only): corridor pair × hour.
- Trip regressions (Section 6.1, Appendix C.2): log(`distance_km`) or log(`Speed`) on the treatment dummies and `Weekday`, with fixed effects for `Year`, `Month` and `Hour`, plus `CTNAME_O` and `CTNAME_D` (distance) or `CTNAME_O_D` (speed). Standard errors are clustered by `Cluster_Variable`. No weights. The speed results by axis and by origin-destination pair enter the six pair dummies together (`Treatment_Denis`, `Treatment_Bellechasse`, `Treatment_Denis_Bellechasse`, `Treatment_Bellechasse_Denis`, `Treatment_Denis_Rachel`, `Treatment_Rachel_Denis`), so the omitted group is `Maisonneuve_Maisonneuve`.

**`Station_Daily_Trips_2014_2022.csv`**: `pk`, `Month`, `Day`, `Weekday`, `Departure`, `Arrival`, `Year`, as above, for every station. A station-day appears only if it has at least one departure and one arrival.

**`Subway_STM_2013_2023.csv`**: `Day`, `Month`, `Year`, `Station` (`Station <name>`), `Entrants` (daily entries). In Section 6.3, the treated stations are the 11 metro stations within 500 m of the Saint-Denis axis in `raw/bike_network_public/reseau-express-velo.geojson.json`: Henri-Bourassa, Sauvé, Crémazie, Jarry, Jean-Talon, Beaubien, Rosemont, Laurier, Mont-Royal and Sherbrooke (Orange line), and De Castelnau (Blue line). The controls are Beaudry, Papineau, Frontenac, Préfontaine, Joliette, Pie-IX and Viau (Green line). "Within 500 m" means a station entrance within 500 m of a segment with `REV_AXE_NU` = 1, which covers both pieces of the axis (`PROJET_NOM` "Saint-Denis" and "Berri/Lajeunesse/Casteln"). The subway sample keeps the days with a mean temperature and total precipitation at McTavish (`raw/weather/`), so it starts in 2014 and loses about 300 dates. The subway event study (Appendix C.4) re-estimates the triple difference with Post = 1 from year y on, for y = 2015-2019, 2022 and 2023, and plots the Treated × Post × Bikeable coefficient relative to its 2019 value.

**`census/reformatted_MTL_CTs_YYYY.csv`**: one row per census tract, keyed by the tract code `CTUID` stored as a number (for example 4620001.0): the column is `GEO_CODE` in the 2016 file and `GEO_NAME` in the 2021 file. The 2016 file also has one row for the whole metropolitan area (`GEO_CODE` 462). The 2021 file uses 2021 tracts, and some of its column names keep Statistics Canada's leading spaces. Missing or suppressed values: the 2016 file uses `..` (not available), `x` (suppressed) and `F` (too unreliable to be published); the 2021 file leaves them empty.

## Notes

- Read census codes (`CTNAME`, `CTNAME_O`, `CTNAME_D`, `CTUID`, `DAUID`, `DBUID`) as text, or leading zeros are lost. Read `pk` as text too: it is numeric through 2022 and `latitude_longitude` in 2023.
- BIXI timestamps: the 2014-2022 files and the 2023 file use different formats; the 2023 file gives stations by name and coordinates rather than by code.
- `Bixi_CTUID_data_2022.gpkg`: 2 of its 720 rows have no `CTUID` (stations with placeholder coordinates in the BIXI station list), and one has no `Weekday`.
- Changes made to raw files:
  - The STM sent Excel workbooks. They are given here as CSV, with the same rows and columns, so that the workbooks' internal properties (staff names, file paths) are not published. The 2013-2023 workbook was compiled by the author from the STM's responses into one sheet.
  - SAAQ: rows for the Montreal administrative region (`REG_ADM` = Montréal (06)), one file per year; tabs and quotes removed from the headers.
  - City collisions: downloaded through the portal's data API, split by year (`AN`), without the API's `_id` and `_full_text` columns.
  - Census tracts: the Montreal census metropolitan area (970 tracts). Dissemination areas: the census divisions of Montréal, Laval and Longueuil (4,531 areas), converted to GeoPackage.
  - Counter files: gzipped, otherwise as published.
- Safety definitions (Section 5, Appendix C.1): a bike collision is a SAAQ row with `IND_VELO` = O (any severity), in months `MS_ACCDN` 4-10; with a casualty means `GRAVITE` Léger or Mortel ou grave; at or near an intersection means `CD_LOCLN_ACCDN` 12 or 33. Counter passages are the 15-minute `nb_passages` summed to daily totals, then April-October totals over the 13 counters with `fiable` = True in both years. `bixi_trips_april_october.csv` counts trips by start month, with 2023 in Montreal local time.

## Licences

Each raw file keeps the licence of its source:
- BIXI Montréal, City of Montreal, SAAQ (Données Québec) and STM open data: Creative Commons Attribution 4.0 (CC BY 4.0). City of Montreal data: source, Ville de Montréal, données ouvertes (<https://donnees.montreal.ca/pages/licence-d-utilisation>), with the dataset titles above.
- Statistics Canada, Statistics Canada Open Licence (<https://www.statcan.gc.ca/en/terms-conditions/open-licence>): Adapted from Statistics Canada, Census Tract Boundary File, 2016 Census (92-168-X); Dissemination Area Boundary File, 2016 Census (92-169-X); Census Profile, 2016 Census (98-316-X2016001); Census Profile, 2021 Census of Population (98-316-X2021001). This does not constitute an endorsement by Statistics Canada of this product.
- Environment and Climate Change Canada, *Daily Climate Observations* (<https://open.canada.ca/data/en/dataset/5f963c2d-d4ed-5a79-8a31-c9c582ca5098>). Contains information licensed under the Open Government Licence - Canada.
- STM subway entries (`raw/subway_stm/` and `clean/subway/Subway_STM_2013_2023.csv`): released by the STM in response to an access-to-information request.

The clean files built by the author are released under CC BY 4.0, except `clean/census/` (Statistics Canada Open Licence) and `clean/subway/Subway_STM_2013_2023.csv` (STM data, as above). See `LICENSE.md`.

## Citation

Cordeau, Hugo (2026). *Data for: Safer, Faster, Farther: Evidence from Montreal's Bike Lane Network*. GitHub repository, <https://github.com/Hugo-Econ/safer-faster-farther-data>.
