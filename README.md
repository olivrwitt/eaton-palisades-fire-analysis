# Visualizing the 2025 Eaton and Palisades Fires Using True and False Color Satellite Imagery

![Fighting the Palisades Fire](eaton-palisades-fire-analysis/media/palisades.webp)

### Authors
Code and analysis written by Oliver Witt, for an assignment written by Carmen Galaz García for the course EDS220 Environmental Data, part of the UCSB Bren School MEDS Curriculum. 

### About
The aim of this workflow is to create false color imagery to visualize fire scars left by the 2025 Eaton Fire and Palisades Fire in Los Angeles, CA.  This workflow also looks at environmental justice aspects of the fires' impacts.  This repository contains all necessary code, data, and analysis for this purpose.

### Repository Structure
The repository structure is shown below:
```{bash}
.
├── README.md
├── data
│   ├── EJI_2024_California
│   │   ├── EJI_2024_California.gdb
│   │   │   ├── a00000001.TablesByName.atx
│   │   │   ├── a00000001.gdbindexes
│   │   │   ├── a00000001.gdbtable
│   │   │   ├── a00000001.gdbtablx
│   │   │   ├── a00000002.gdbtable
│   │   │   ├── a00000002.gdbtablx
│   │   │   ├── a00000003.gdbindexes
│   │   │   ├── a00000003.gdbtable
│   │   │   ├── a00000003.gdbtablx
│   │   │   ├── a00000004.CatItemsByPhysicalName.atx
│   │   │   ├── a00000004.CatItemsByType.atx
│   │   │   ├── a00000004.FDO_UUID.atx
│   │   │   ├── a00000004.gdbindexes
│   │   │   ├── a00000004.gdbtable
│   │   │   ├── a00000004.gdbtablx
│   │   │   ├── a00000004.horizon
│   │   │   ├── a00000004.spx
│   │   │   ├── a00000005.CatItemTypesByName.atx
│   │   │   ├── a00000005.CatItemTypesByParentTypeID.atx
│   │   │   ├── a00000005.CatItemTypesByUUID.atx
│   │   │   ├── a00000005.gdbindexes
│   │   │   ├── a00000005.gdbtable
│   │   │   ├── a00000005.gdbtablx
│   │   │   ├── a00000006.CatRelsByDestinationID.atx
│   │   │   ├── a00000006.CatRelsByOriginID.atx
│   │   │   ├── a00000006.CatRelsByType.atx
│   │   │   ├── a00000006.FDO_UUID.atx
│   │   │   ├── a00000006.gdbindexes
│   │   │   ├── a00000006.gdbtable
│   │   │   ├── a00000006.gdbtablx
│   │   │   ├── a00000007.CatRelTypesByBackwardLabel.atx
│   │   │   ├── a00000007.CatRelTypesByDestItemTypeID.atx
│   │   │   ├── a00000007.CatRelTypesByForwardLabel.atx
│   │   │   ├── a00000007.CatRelTypesByName.atx
│   │   │   ├── a00000007.CatRelTypesByOriginItemTypeID.atx
│   │   │   ├── a00000007.CatRelTypesByUUID.atx
│   │   │   ├── a00000007.gdbindexes
│   │   │   ├── a00000007.gdbtable
│   │   │   ├── a00000007.gdbtablx
│   │   │   ├── a00000009.gdbindexes
│   │   │   ├── a00000009.gdbtable
│   │   │   ├── a00000009.gdbtablx
│   │   │   ├── a00000009.horizon
│   │   │   ├── a00000009.spx
│   │   │   ├── gdb
│   │   │   └── timestamps
│   │   ├── EJI_DATADICTIONARY_2024.csv
│   │   └── EJI_DATADICTIONARY_2024.xlsx
│   ├── Eaton_Perimeter_20250121
│   │   ├── Eaton_Perimeter_20250121.cpg
│   │   ├── Eaton_Perimeter_20250121.dbf
│   │   ├── Eaton_Perimeter_20250121.prj
│   │   ├── Eaton_Perimeter_20250121.shp
│   │   ├── Eaton_Perimeter_20250121.shx
│   │   └── Eaton_Perimeter_20250121.xml
│   ├── Palisades_Perimieter_20250121
│   │   ├── Palisades_Perimieter_20250121.cpg
│   │   ├── Palisades_Perimieter_20250121.dbf
│   │   ├── Palisades_Perimieter_20250121.prj
│   │   ├── Palisades_Perimieter_20250121.shp
│   │   ├── Palisades_Perimieter_20250121.shx
│   │   └── Palisades_Perimieter_20250121.xml
│   └── landsat8-2025-02-23-palisades-eaton.nc
├── eji.ipynb
├── fire-analysis.qmd
├── media
│   └── palisades.webp
└── satellite.ipynb
```

Data is stored in the "data" folder.
The `landsat8-2025-02-23-palisades-eaton.nc` data set is a simplified collection of bands (red, green, blue, near-infrared and shortwave infrared) from the Landsat Collection 2 Level-2 atmospherically corrected surface reflectance data, collected by the Landsat 8 satellite.
The Eaton and Palisades shapefiles contain the perimeters of their respective fire areas.

Images are stored in the "media" folder.

Full code and workflow for satellite imagery analysis can be found in `satellite.ipynb`.

Full code and workflow for EJI (environmental justice) analysis can be found in `eji.ipynb`.

Final output blog post can be found in `fire-analysis.qmd`.

### Data

The `landsat8-2025-02-23-palisades-eaton.nc` data set is a simplified collection of bands (red, green, blue, near-infrared and shortwave infrared) from the Landsat Collection 2 Level-2 atmospherically corrected surface reflectance data, collected by the Landsat 8 satellite.  This data is sourced from the [Microsoft Planetary Computer data catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2)[^5].

The Eaton and Palisades shapefiles contain the perimeters of the burned areas resulting from the corresponding fire.
These datasets were downloaded from the official website of the [County of Los Angeles Enterprise GIS](https://egis-lacounty.hub.arcgis.com).[^6]  The original data came from CAL FIRE's [Historical Fire Perimeter Dataset](https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Historic_Fire_Perimeters/FeatureServer).

### References
Eaton and Palisades fire perimeter data sourced from:
“Palisades and Eaton Dissolved Fire Perimeters (2025).” County Of Los Angeles Enterprise GIS, January 21, 2025. https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about. 

The Landsat satellite band data is sourced from the Microsoft Planetary Computer data catalog:
“Microsoft Planetary Computer.” Landsat Collection 2 Level-2. Accessed November 16, 2026. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. 

Fire impact information is sourced from:
CAL FIRE. "Eaton Fire." Incident page. Last updated August 6, 2026. https://www.fire.ca.gov/incidents/2025/1/7/eaton-fire.
and:
CAL FIRE. "Palisades Fire." Incident page. Last updated April 9, 2026. https://www.fire.ca.gov/incidents/2025/1/7/palisades-fire.

False color imagery background information from:
NASA Earth Observatory. "Why Is That Forest Red and That Cloud Blue? How to Interpret a False-Color Satellite Image." NASA Earth Observatory, March 14, 2014. Last updated December 8, 2025. https://science.nasa.gov/earth/earth-observatory/how-to-interpret-a-false-color-satellite-image/.
