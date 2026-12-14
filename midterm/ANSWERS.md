# Midterm Assignment – Answer Sheet

**Student name:** Yutong Zhang  
**Date:** 16 December 2026  
**Case study:** Soest Urban Heat Digital Twin (CesiumJS)

## Preparation: existing Digital Twins

I used official descriptions and illustrations for these comparisons, rather than hands-on tests.

### Example 1: Helsinki Energy and Climate Atlas

**Link for access:** [Atlas](https://kartta.hel.fi/3d/atlas/) · [City of Helsinki explanation](https://www.hel.fi/en/decision-making/information-on-helsinki/maps-and-geospatial-data/helsinki-3d#energy-and-climate-atlas)

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | The Atlas connects Helsinki's 3D city models with building energy information to support energy renovation and renewable-energy decisions. |
| What questions can it answer? | It shows estimated building energy use, heating demand, and solar and geothermal potential. |
| What is positive? | I find the connection between a building and its information useful. It helps users see where the numbers belong. |
| What would you have done differently? | For my project, I would make dates and the distinction between measurements and estimates prominent. |
| Who are the target audience and stakeholders? | City planners, residents, housing companies and energy-service companies. |
| How are outcomes measured? | Outputs include energy demand and renewable-energy potential. Actual savings or planning benefits would need separate evaluation. |

I would borrow its way of connecting thematic data with a 3D city, while using outdoor temperature as my subject. [1]

### Example 2: Urban Digital Climate Twin (UDK), Mannheim demonstration

**Link for access:** [Official project description and illustrations](https://www.klimazwilling.de/en/). The application requires an arranged demonstration; public material is available on this website.

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | UDK combines urban geodata, climate modelling and monitoring to support climate-sensitive municipal decisions. Mannheim is the demonstration city shown on its website. |
| What questions can it answer? | Its documented modules examine heat patterns, cold-air movement, wind conditions and changes associated with planning scenarios. |
| What is positive? | The environmental information is shown within the surrounding city and changes over time. This is relevant to my Soest project. |
| What would you have done differently? | I would begin with fewer functions, concentrating on air temperature, LST and sensor observations. |
| Who are the target audience and stakeholders? | Municipal climate and planning departments, specialist consultants, infrastructure operators and other organisations affected by urban climate. |
| How are outcomes measured? | Outputs include air temperature, wind and physiological equivalent temperature. Model checks against measurements and scenario comparisons can assess technical results. |

I would borrow the connection between observations, analysis and display, while keeping the functions manageable. [2]

## 1. Decision Making

### 1.1 Your study case

**Study case**

My study area is Soest, North Rhine-Westphalia, Germany. It is also the area of my MSc research, and I have discussed this connection with my supervisors. The course project focuses on displaying temperature data or research outputs together with urban spatial layers.

Soest's existing sensor network provides air-temperature observations for my research. Satellite land surface temperature (LST) describes surfaces, while air temperature describes the surrounding air. My research asks whether combining observations, LST and urban environmental information can represent air-temperature patterns more effectively than LST alone.

**What is your Digital Twin goal?**

My goal is a CesiumJS prototype for municipal climate-adaptation staff to examine temperature patterns alongside buildings, vegetation and water. I will add modelled air-temperature maps if checked research outputs are available within the course period. Users could then compare these with matching LST and sensor measurements.

**What questions can your Digital Twin answer?**

- Which locations appear warmer at a selected observation time?
- Do modelled air temperature and matching LST show the same warmer locations, and how do these compare with independent sensor measurements?
- Which locations repeatedly appear relatively warm across the available maps?
- Where are there measurements or independent prediction checks, and where is information missing?

**Who are your target audience and stakeholders?**

These are intended users. Their needs and knowledge levels are working assumptions to be checked with municipal contacts.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy | Domain knowledge |
| --- | --- | --- | --- | --- | --- |
| Municipal climate-adaptation staff | Primary users examining local heat conditions | Clear evidence of warmer locations and data limitations | Time selection, comparable layers, sensor references and sources | Medium: assumed familiarity with maps | High: expected knowledge of local adaptation issues |
| Urban planners | Users examining the surrounding built environment | Temperature patterns understandable in their urban setting | Buildings, vegetation and water alongside temperature | Medium–high: likely GIS experience | Medium: heat interpretation may need explanation |

**Summary of the user requirements: what are the expected outcomes and measurements?**

Users should be able to locate warmer areas and compare the available evidence. The viewer will distinguish measured AT, modelled AT and LST. Each layer will show its date, unit, source and valid coverage. AT maps compared over time will use a consistent colour scale.

The indicators describe heat information for users. Prediction accuracy and interface checks are assessed separately.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Spatial air-temperature contrast | Each cell's predicted air temperature relative to the mean over the valid mapped area | °C difference | Each accepted heatwave acquisition |
| Relatively warm locations | Cells above the spatial 90th percentile of modelled air temperature | Cell locations and area (ha) | Each accepted acquisition |
| Warm-area frequency | Number of maps in which a cell is relatively warm divided by the number compared; minimum two maps | % of compared maps, with observation count | After adding a comparable map |

I will compare the common valid area and treat daytime and nighttime separately, following my proposal. The percentile describes relative warmth. Useful observation times and spatial detail will be discussed with municipal users.

## 2. Collection and Interactions

### 2.1 Data needs

These are planned sources. I will check actual observations, dates, coverage and permissions before fixing the demonstration period.

| Data needed | Purpose and working format | Available? | Licence / public sharing | Source and access |
| --- | --- | --- | --- | --- |
| Soest sensor records | Measured air temperature; station/time table in CSV and approved point features in GeoJSON | Partly: network documented; usable records and access to confirm | Permission-dependent; I will confirm redistribution of observations and locations | Municipal climate-monitoring network; access through research contacts; background in [3] |
| ECOSTRESS LST | Surface-temperature comparison and thesis predictor; ECO_L2T_LSTE V003, 70 m COG/GeoTIFF | Public product; usable Soest scenes to check | NASA open data; retain product citation and check distribution terms | [NASA product record](https://data.nasa.gov/dataset/ecostress-tiled-land-surface-temperature-and-emissivity-instantaneous-l2-global-70-m-v003), accessed through Earthdata |
| Sentinel-2 L2A | Vegetation context/NDVI; GeoTIFF | Public source; suitable dates to check | Copernicus free, full and open data; required acknowledgement retained | [Copernicus Data Space](https://dataspace.copernicus.eu/), download and calculate NDVI |
| NRW buildings | Building height/coverage for research; LoD2 geometry for display | Official source available; Soest coverage to check | Data licence Germany Zero 2.0; retain source/version metadata | [Geobasis NRW](https://ogc-api.nrw.de/3dg/v1): CityGML download and 3D Tiles service |
| NRW water features | Water context and distance-to-water input; GML to GeoPackage/GeoJSON | Official source available; extraction to check | Data licence Germany Zero 2.0; record the selected distribution | [INSPIRE Hydro ATKIS Basis-DLM](https://www.govdata.de/suche/daten/inspire-nw-hydro-physische-gewasser-atkis-basis-dlm), WFS |
| Soest boundary | Define and clip the AOI; official DVG1 boundary converted to GeoPackage | Public source; extract the Soest municipality | Data licence Germany Zero 2.0 | [NRW administrative boundaries](https://www.opengeodata.nrw.de/produkte/geobasis/vkg/dvg/), download and select Soest |
| Research outputs | Modelled air temperature, warm-area frequency and test-site errors; GeoTIFF/CSV | Not assumed complete; depends on thesis progress | Check permissions inherited from inputs before publishing | My research workflow; import only checked outputs |

Humidity/wind and DWD records belong to the broader research workflow. The viewer can import its dated outputs. Sources and licences will be recorded in `final/data/README.md`; restricted inputs will be described rather than uploaded.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

I will join station records by station ID and timestamp, match temperature layers by acquisition time and align spatial inputs to the same AOI. The numerical rasters will retain their analysis grid. Display images and GeoJSON will be prepared in WGS84 for the web view. Reprojection or a finer display grid will not create finer temperature information.

#### Proposed architecture and services

I will store original inputs separately from checked tables, GeoTIFF outputs and web-display files. A metadata catalogue will list the available layers and observation times.

CesiumJS will consume the official NRW 3D Tiles service. Water data will be obtained through WFS during preparation. To provide a service myself, I plan a small read-only Python REST service for permitted observations and layer information, using JSON/GeoJSON. Another client could access these independently of my viewer. FastAPI is the proposed implementation; hosting will be tested early. [4–5]

```mermaid
flowchart TD
    S["Soest records and research outputs"] --> P["Python and QGIS preparation"]
    E["ECOSTRESS, Sentinel-2 and water"] --> P
    P --> D["Checked CSV, GeoTIFF and web files"]
    D --> R["Provided REST service: JSON and GeoJSON"]
    R --> V["CesiumJS interface"]
    B["Consumed NRW LoD2 3D Tiles"] --> V
    V --> U["Municipal user inspects and compares"]
```

CesiumJS is already specified in my proposal and supports web layers and 3D city data. My Twinmotion exercise was useful for a video, while this project needs time selection and point queries. GeoServer/PostGIS is an alternative, but a small Python service requires less administration for this prototype. [4–5]

#### 3D representation

LoD2 buildings provide heights and simplified roofs that help users recognise the urban setting. Detailed façades and interiors are unnecessary for this question. Temperature overlays will represent the mapped near-surface field, not temperatures throughout building volumes or measurements on every roof. A 70 m LST input cannot justify street-corner precision.

### 3.2 How can you process the data?

I will check timestamps, coordinates, units, missing values and coverage. The research will match sensor AT with ECOSTRESS LST, NDVI, building coverage/height, distance to water and available local weather inputs. OLS and Random Forest will be compared, reserving complete sensor sites for independent testing. MAE and RMSE will describe prediction errors. The resulting AT maps and matching LST will be compared with independent observations; the course viewer will import these outputs when available.

GeoTIFFs will remain the numerical originals. I will prepare georeferenced display images, legends and a catalogue containing acquisition time, units, extent, source and model version. Sensor popups will use the checked source table. Site-level MAE/RMSE will be labelled as test-site evidence, not citywide uncertainty estimates.

For updates, I will first add historical observations in order. New valid outputs will enter the catalogue while earlier layers remain available. Rejected inputs will create no new map. The availability of new inputs and arrangements for automatic updates will be discussed with the municipality of Soest. Update timing depends on suitable satellite observations and other required inputs.

### 3.3 Flowchart

```mermaid
flowchart TD
    A["Check and match sensor AT, LST and environmental inputs"] --> B["Thesis: OLS/RF and independent station tests"]
    B --> C["AT maps, matching LST and test-site errors"]
    C --> D["Prepare web layers and dated metadata"]
    D --> E["Display and compare in CesiumJS"]
    S["Sensor observations and urban context"] --> E
    E --> F["Check display and update behaviour"]
    N["New valid observations"] --> A
```

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Preparation | Clip, reproject and inspect layers | QGIS | I can inspect alignment before web display |
| Data organisation | Check station/time tables and catalogue outputs | Python | Repeatable preparation and connection to my research |
| Service provision | Read-only JSON/GeoJSON responses | FastAPI, proposed | Small Python service with documented requests |
| Visualisation | Imagery overlays, point queries and 3D buildings | CesiumJS | Matches the proposed research platform |
| Verification | Compare display with source records and test requests | QGIS, Python and browser | Checks meaning and values as well as appearance |

## 4. Insights

### 4.1 UI mockup

![Planned Soest interface](figures/soest_ui_mockup.png)

*Figure 1. Interface wireframe showing the planned layout and controls. The map area is a placeholder, not a research result.*

### 4.2 User interaction and expected outcomes

Users will choose an available time, switch between AT and LST, and show contextual layers. The prototype will open at the Soest extent and support navigation between an overview and local areas. Selecting a sensor will show its time and measured temperature, with matched prediction/LST where available. Supporting layers will show warm-area frequency and independent test-site errors when those outputs exist.

Before submission, I will check layer alignment, units, legends, time selection and popup values against source files. I will test that adding a layer preserves earlier times and that the service works outside the viewer. If municipal review is feasible, I will ask users to locate a warmer area and explain a comparison; otherwise, user validation remains future work.

I expect a working prototype that makes available temperature evidence easier to examine in its urban setting. It will support further investigation of warmer locations. Cooling effects of interventions would require separate analysis.

### 4.3 Work plan, risks and fallback

| Period | Planned work and checkpoint |
| --- | --- |
| 17–23 December | Confirm records, permissions and demonstration AOI; test NRW buildings, a temperature overlay and service deployment |
| 24–30 December | Prepare checked sample layers, station tables and metadata; confirm usable observation times |
| 31 December–6 January | Build the CesiumJS view and read-only service; check layer alignment |
| 7–13 January | Add time selection, popups and update handling; import available research outputs |
| 14–20 January | Verify comparisons and service requests; prepare presentation and recorded demonstration |
| 21–27 January | Present on 22 January; document limitations, feedback and corrections |
| 28–29 January | Check repository access, sources, instructions and final submission |

The main risk is that validated AT maps will not be ready within the course period. My fallback is to demonstrate integration with available, permitted sensor observations and LST, and report the missing AT output. With one map, I will omit frequency analysis. For slow rendering, I will reduce the demonstration extent. Hosting will be tested early; if only a local demonstration works, I will document that limitation.

## References

1. City of Helsinki. *Helsinki 3D*, especially “Energy and Climate Atlas”. https://www.hel.fi/en/decision-making/information-on-helsinki/maps-and-geospatial-data/helsinki-3d
2. GEO-NET and planGIS. *Urban Digital Climate Twin*. https://www.klimazwilling.de/en/
3. Fachhochschule Südwestfalen (2024). *Stadt und Fachhochschule erforschen gemeinsam den Klimawandel*. https://www.fh-swf.de/de/ueber_uns/presse/article_detail_preview_4194.php
4. Cesium. *CesiumJS documentation*: [3D Tiles](https://cesium.com/learn/cesiumjs/ref-doc/Cesium3DTileset.html), [GeoJSON](https://cesium.com/learn/cesiumjs/ref-doc/GeoJsonDataSource.html), [georeferenced imagery](https://cesium.com/learn/cesiumjs/ref-doc/SingleTileImageryProvider.html).
5. FastAPI. *Official documentation*. https://fastapi.tiangolo.com/
6. NASA/LP DAAC. *ECOSTRESS ECO_L2T_LSTE V003*. https://doi.org/10.5067/ECOSTRESS/ECO_L2T_LSTE.003
7. Geobasis NRW. *3D building data and services*. https://ogc-api.nrw.de/3dg/v1
8. Copernicus. *Sentinel data licence*. https://ewds.climate.copernicus.eu/licences/ec-sentinel
9. Geobasis NRW. *Administrative boundaries and data-use terms*. [DVG](https://www.bezreg-koeln.nrw.de/geobasis-nrw/produkte-und-dienste/verwaltungskarten-und-grenzen/digitale-verwaltungsgrenzen) · [Data-use terms](https://www.bezreg-koeln.nrw.de/system/files/media/document/file/lizenzbedingungen_geobasis_nrw.pdf).
