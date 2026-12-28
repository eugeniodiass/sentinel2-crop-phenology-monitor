# Sentinel-2 Crop Phenology Monitor

End-to-end Python and Jupyter Notebook pipeline (`notebooks/01_ndvi_phenology_maringa.ipynb`) for monitoring crop phenology and canopy moisture across five agricultural parcels (`P01`–`P05`) in Maringá, Paraná, Brazil, during the `2025/2026` agricultural season. The workflow queries cloud-hosted Sentinel-2 Level-2A imagery via STAC, enforces strict geometric and radiometric quality control, exports a parcel-level time-series table, and generates publication-ready time-series and peak-season spatial visualizations without legacy parcel labels or coordinate fallbacks.

## Methodological Overview

- **Parcel Geometries & CRS Validation:** Loads `data/raw/maringa_parcels.geojson`, reprojects features to `EPSG:31982` (SIRGAS 2000 / UTM zone 22S), and asserts geometry validity, non-nullness, and uniqueness of `parcel_id` (`P01`–`P05`). Validated net ellipsoidal total area is `261.9965 ha`, alongside planar check `area_ha_calc` summing to `261.8491 ha`.
- **STAC Acquisition:** Searches the Microsoft Planetary Computer STAC catalog (`sentinel-2-l2a`) across MGRS tiles `22KCV` and `22KDV` for `2025-10-01` to `2026-08-31` with `eo:cloud_cover < 35.0`.
- **Daily Cube Loading & Radiometric Scaling:** Loads `B04`, `B08`, `B11`, and `SCL` at 10 m resolution (`groupby="solar_day"`) using `odc.stac.load`. Reflectance scaling applies `OFFSET_DN = 1000.0` and `SCALE_DN = 10000.0`, treating `0` as `NaN`.
- **Quality Control & Usability Filtering:** Masks pixels with Scene Classification Layer (`SCL`) restricted to `[4, 5]`, computes per-parcel `valid_pixel_fraction`, and flags `is_usable` when `valid_pixel_fraction >= MIN_VALID_FRAC` (`0.70`).
- **Spectral Indices & Peak Mapping:** Computes `NDVI` and Gao `NDWI` (mean and median per parcel and date). Peak spatial NDVI (`ndvi_peak_spatial_map.png`) is anchored on `2026-01-26`, restricted to acquisition dates with complete `5/5` parcel coverage.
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
data/processed/parcel_phenology_timeseries_simple.csv: Parcel-level phenology table sorted by parcel_id and date, with columns date, parcel_id, area_ha, valid_pixel_fraction, is_usable, ndvi_mean, ndvi_median, ndwi_mean, and ndwi_median.

outputs/figures/ndvi_simple_timeseries.png: Time series of mean NDVI per parcel (P01–P05) across usable dates.

outputs/figures/ndvi_ndwi_dual_timeseries.png: Stacked dual time series of mean NDVI and Gao NDWI with a 0.0 reference line.

outputs/figures/ndvi_peak_spatial_map.png: Spatial NDVI raster map in EPSG:31982 with parcel boundaries overlaid for the 5/5 peak coverage date (2026-01-26).

Dependencies & Execution
Core Dependencies
geopandas, shapely, rasterio, affine

pystac-client, planetary-computer, odc-stac

numpy, pandas, matplotlib

Step-by-Step Execution
Create and activate a Python virtual environment (.venv), ensuring the geospatial and STAC dependencies above are installed.

Open notebooks/01_ndvi_phenology_maringa.ipynb.

Execute all notebook cells sequentially from configuration and GeoJSON validation through STAC loading, CSV export, and figure generation.

Confirm that data/processed/parcel_phenology_timeseries_simple.csv and all three PNG files under outputs/figures/ are present and non-empty before committing.

Limitations & Technical Notes
Planar vs. Ellipsoidal Area: Planar area_ha_calc computed in EPSG:31982 (261.8491 ha total) differs slightly from the validated net ellipsoidal reference (261.9965 ha).

Residual Mask Artifacts: Full-extent spatial maps can still show minor SCL-masked gaps outside parcel boundaries even on dates with full 5/5 parcel usability.

Cloud & Tile Dependency: Scene availability, daily composites, and usable observation counts depend on Planetary Computer STAC indexing and eo:cloud_cover < 35.0 filtering across 22KCV and 22KDV.