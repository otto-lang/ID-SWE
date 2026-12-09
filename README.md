# Idaho Gridded SWE Monitor (ID-SWE)

**[View the interactive snow monitor](https://otto-lang.github.io/ID-SWE/)**

ID-SWE provides daily maps of snow water equivalent (SWE) across Idaho and surrounding watersheds using five publicly available gridded snow products. The monitor complements point-based snow observations by showing the spatial distribution of snowpack conditions relative to historical conditions for the same time of year.

SWE is the depth of liquid water contained in the snowpack. It is an important indicator of seasonal water storage and potential snowmelt runoff.

## Datasets

| Product | Native spatial resolution | Approach | Data source |
|---|---:|---|---|
| UA-SWE | 800 m | Observation-informed snow estimates | [University of Arizona](https://climate.arizona.edu/data/UA_SWE/) |
| SNODAS | ~1 km | Snow modeling and data assimilation | [NOAA / NSIDC](https://nsidc.org/data/g02158/versions/1) |
| National Water Model (NWM) | 1 km | Land surface and hydrologic modeling | [NOAA NWM archive](https://registry.opendata.aws/nwm-archive/) |
| ERA5-Land | ~9 km (0.1° distributed grid) | Land surface reanalysis | [Copernicus Climate Data Store](https://doi.org/10.24381/cds.e2161bac) |
| NLDAS-2 (Noah) | 0.125° (~12.5 km) | Land surface modeling | [NASA GES DISC](https://doi.org/10.5067/T4OW83T8EXDO) |

### University of Arizona SWE (UA-SWE / SWANN)

Combines ground-based snow observations, including SNOTEL and cooperative station measurements, with gridded meteorological information and snow modeling to estimate daily SWE and snow depth. ID-SWE uses the 800 m product; the underlying 4 km dataset and higher-resolution mapping methodology are documented by Broxton et al. (2019, 2024).

### Snow Data Assimilation System (SNODAS)

Developed by NOAA's National Operational Hydrologic Remote Sensing Center, SNODAS integrates snow modeling with available ground, airborne and satellite observations to estimate daily snowpack conditions across the contiguous United States. The archive begins in 2003 (NOHRSC, 2004).

### National Water Model (NWM)

NOAA's National Water Model simulates hydrologic conditions using meteorological forcing and a coupled land surface and hydrologic modeling framework. ID-SWE uses SWE from operational analysis output and historical NWM version 3 retrospective simulations to establish the reference climatology. Differences between operational and retrospective model configurations may affect comparisons.

### ERA5-Land

Produced by ECMWF for the Copernicus Climate Change Service, ERA5-Land simulates land surface conditions using meteorological forcing from ERA5. Its hourly record extends back to 1950. The SWE estimate is model-derived rather than directly assimilated from snow observations (Muñoz-Sabater et al., 2021).

### North American Land Data Assimilation System Phase 2 (NLDAS-2)

ID-SWE uses the Noah land surface model output from NLDAS-2, which simulates snow accumulation and melt using observation-informed meteorological forcing. Hourly data extend back to 1979. Its relatively coarse grid limits representation of mountain-scale snow variability (NLDAS Project, 2021).

## Methods and interpretation

Each product is compared against its own historical SWE climatology for the same calendar day, using a nominal 2003–2022 reference period. The website displays the reference period and available number of years for each product.

**Percent of median = 100 × current SWE / historical median SWE**

- **Gridded maps:** SWE at each grid cell relative to its historical daily median.
- **Subbasin maps:** Current basin SWE volume relative to the historical median volume of basin SWE for the given date.
- **Statewide SWE:** Aggregate SWE across the included basins relative to the corresponding historical median. The domain includes some areas outside Idaho and excludes certain catchments.

Values below 100% indicate below-median SWE; values above 100% indicate above-median SWE. Grey or transparent areas indicate unavailable or masked estimates. Ratios can be very large when historical SWE is small, particularly early or late in the snow season.

Products are mapped to a common display grid; this does not increase their native information content. Differences among products reflect meteorological forcing, model structure, assimilation methods, resolution and observation availability. Agreement is not an independent measure of accuracy, and percent-of-median values do not directly compare absolute SWE volumes across products.

## Daily updates

The processing workflow runs on Boise State University's Borah high-performance computing cluster, with daily job submission scheduled for 10 a.m. Mountain Time. It downloads new SWE data, updates the archive, calculates anomalies, exports map overlays and statistics, and publishes the results to GitHub Pages.

UA-SWE, SNODAS and NWM target the previous day; ERA5-Land and NLDAS-2 target five days before processing. Actual availability may vary. Check the observation date shown for each product; updates may be delayed by source availability or processing failures.

## References and data access

- Broxton, P., Zeng, X., & Dawson, N. (2019). *Daily 4 km gridded SWE and snow depth from assimilated in-situ and modeled data over the conterminous US, Version 1* [Data set]. NASA NSIDC DAAC. https://doi.org/10.5067/0GGPB220EX6A
- Broxton et al. (2024). Improving mountain snowpack estimation using machine learning with Sentinel-1, the Airborne Snow Observatory, and University of Arizona snowpack data. *Earth and Space Science*. https://doi.org/10.1029/2023EA002964. Associated 800 m data: https://doi.org/10.5281/zenodo.10215985
- National Operational Hydrologic Remote Sensing Center (NOHRSC). (2004). *Snow Data Assimilation System (SNODAS) data products at NSIDC, Version 1* [Data set]. NSIDC. https://doi.org/10.7265/N5TB14TC
- National Oceanic and Atmospheric Administration (NOAA). (n.d.). *National Water Model* [Data archive]. https://registry.opendata.aws/nwm-archive/
- Muñoz-Sabater, J., et al. (2021). ERA5-Land: A state-of-the-art global reanalysis dataset for land applications. *Earth System Science Data, 13*, 4349–4383. https://doi.org/10.5194/essd-13-4349-2021. Hourly data: https://doi.org/10.24381/cds.e2161bac
- NLDAS Project. (2021). *NLDAS Noah Land Surface Model L4 Hourly 0.125 × 0.125 degree V2.0* (D. M. Mocko, Ed.) [Data set]. NASA GES DISC. https://doi.org/10.5067/T4OW83T8EXDO

## About

Developed by Dr. Otto Lang, PostDoc at Boise State University. This is an independent research visualization intended to support snow monitoring and water resource applications. It is not an official NRCS snow survey product or streamflow forecast.

Questions or feedback: [GitHub Issues](https://github.com/otto-lang/ID-SWE/issues).
ottolang@boisestate.edu
