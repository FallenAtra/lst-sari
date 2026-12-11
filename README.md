# Land Surface Temperature of Sari County (Landsat 8/9, Summer 2025)

Daytime land surface temperature (LST) of Sari County, Mazandaran, Iran, and its relationship with vegetation (NDVI), using Python and Google Earth Engine.

![LST map](outputs/lst_sari.png)

## Goal
Map summer surface temperature and quantify how it relates to vegetation cover.

## Data
- Landsat 8 and 9 Collection 2 Level 2 (`LANDSAT/LC08/C02/T1_L2`, `LANDSAT/LC09/C02/T1_L2`), June–August 2025, cloud cover < 30% (36 images)
- Boundary: FAO GAUL 2015 (level 2); county borders have changed since, so the area may differ from the current boundary

## Method
1. Cloud, shadow, cirrus and fill masking with QA_PIXEL
2. LST (°C) from ST_B10 using the Collection 2 scale factors (0.00341802 × DN + 149.0 K, minus 273.15)
3. NDVI from SR_B5 and SR_B4 after applying reflectance scale factors
4. Median composite for the season
5. Mean LST per NDVI class and Pearson correlation on 3000 random pixels (30 m)

## Results
- LST ranged from 20.6 °C to 55.1 °C (mean 35.3 °C)
- LST and NDVI are strongly negatively correlated (r = -0.86, n = 3000)

| NDVI class | Mean LST (°C) |
|---|---|
| < 0.2 | 43.9 |
| 0.2–0.4 | 43.0 |
| 0.4–0.6 | 38.7 |
| > 0.6 | 31.5 |

Densely vegetated areas were about 12 °C cooler than sparsely vegetated surfaces. The hottest areas are in the eastern part of the county and the northern plains around Sari city, while the coolest areas are in the south-west.

![LST vs NDVI](outputs/lst_vs_ndvi.png)

## Limitations
- LST is the satellite overpass value (around 10 a.m. local time), not air temperature
- The NDVI–LST relationship is non-linear and saturates at high NDVI; elevation, slope and aspect also affect LST and were not controlled for
- Only one season (summer 2025) and a median composite were used
- Thermal data are resampled to 30 m from a coarser native resolution

## How to run
`pip install -r requirements.txt`, run `earthengine authenticate`, set your own project ID and run `lst-sari.ipynb`.