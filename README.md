# Sentinel-2 Crop Phenology Monitor

End-to-end Python and Jupyter Notebook pipeline (`notebooks/01_ndvi_phenology_maringa.ipynb`) for monitoring crop phenology and canopy moisture across five agricultural parcels (`P01`–`P05`) in Maringá, Paraná, Brazil, during the `2025/2026` agricultural season. The pipeline queries Sentinel-2 Level-2A imagery from Microsoft Planetary Computer via STAC, enforces strict geometric and radiometric quality control, exports a parcel-level time-series CSV, and generates time-series and peak-season spatial visualizations without legacy parcel labels or coordinate fallbacks.

## Methodological Overview

- **Parcel Geometries & CRS Validation:** Loads `data/raw/maringa_parcels.geojson`, reprojects geometries to `EPSG:31982` (SIRGAS 2000 / UTM zone 22S), and validates geometry integrity plus uniqueness of `parcel_id` (`P01`–`P05`). Validated net ellipsoidal total area is `261.9965 ha`, alongside a planar check (`area_ha_calc`) summing to `261.8491 ha`.
- **STAC Acquisition:** Queries the Microsoft Planetary Computer STAC catalog (`sentinel-2-l2a`) across tiles `22KCV` and `22KDV` for `2025-10-01` to `2026-08-31` with `eo:cloud_cover < 35.0`.
- **Daily Cube Loading & Radiometric Scaling:** Loads `B04`, `B08`, `B11`, and `SCL` at 10 m resolution (`groupby="solar_day"`) via `odc.stac.load`, applying `OFFSET_DN = 1000.0`, `SCALE_DN = 10000.0`, and treating `0` as `NaN`.
- **Quality Control & Usability Filtering:** Masks pixels with Scene Classification Layer (`SCL`) restricted to `[4, 5]`, computes per-parcel `valid_pixel_fraction`, and flags `is_usable` when `valid_pixel_fraction >= MIN_VALID_FRAC` (`0.70`).
- **Spectral Indices & Peak Mapping:** Computes `NDVI` and Gao `NDWI` (mean and median per parcel and date). The peak spatial map (`ndvi_peak_spatial_map.png`) is anchored on `2026-01-26`, restricted to dates with full `5/5` parcel coverage.
- **Codebase Hygiene:** Refactored to remove legacy `LABELS_EN`, the `label` output column, and `PARCELS_UTM` fallback blocks.

## Repository Structure

```text
sentinel2-crop-phenology-monitor/
├── data/
│   ├── raw/
│   │   └── maringa_parcels.geojson
│   └── processed/
│       └── parcel_phenology_timeseries_simple.csv
├── notebooks/
│   └── 01_ndvi_phenology_maringa.ipynb
├── outputs/
│   └── figures/
│       ├── ndvi_simple_timeseries.png
│       ├── ndvi_ndwi_dual_timeseries.png
│       └── ndvi_peak_spatial_map.png
└── README.md

Outputs & Schema
data/processed/parcel_phenology_timeseries_simple.csv: Parcel-level phenology table ordered by parcel_id and date with columns date, parcel_id, area_ha, valid_pixel_fraction, is_usable, ndvi_mean, ndvi_median, ndwi_mean, and ndwi_median.

outputs/figures/ndvi_simple_timeseries.png: Mean NDVI trajectory across parcels (P01–P05) over usable dates.

outputs/figures/ndvi_ndwi_dual_timeseries.png: Stacked NDVI and Gao NDWI time series with a 0.0 moisture reference line.

outputs/figures/ndvi_peak_spatial_map.png: Spatial NDVI raster map in EPSG:31982 with parcel boundaries for the 5/5 peak coverage date (2026-01-26).

Dependencies & Execution
Core Dependencies
geopandas, shapely, rasterio, affine

pystac-client, planetary-computer, odc-stac

numpy, pandas, matplotlib

Step-by-Step Execution
Create and activate a Python virtual environment (.venv) with the geospatial and STAC dependencies installed.

Open notebooks/01_ndvi_phenology_maringa.ipynb.

Run all cells sequentially to validate geometries, query STAC, export data/processed/parcel_phenology_timeseries_simple.csv, and generate the three PNG figures under outputs/figures/.

Verify git status and confirm that all outputs are present before committing.

Limitations & Technical Notes
Planar vs. Ellipsoidal Area: Planar area_ha_calc in EPSG:31982 (261.8491 ha total) differs slightly from the validated net ellipsoidal reference (261.9965 ha).

Residual Mask Artifacts: Full-extent maps can still show minor SCL-masked gaps outside parcel boundaries even on 5/5 coverage dates.

Cloud & Tile Dependency: Observation counts and usable dates depend on Planetary Computer STAC indexing and eo:cloud_cover < 35.0 filtering across 22KCV and 22KDV.