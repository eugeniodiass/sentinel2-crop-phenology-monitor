# Sentinel-2 Crop Phenology Monitor: Maringá, Paraná, Brazil

A reproducible Python pipeline (GeoPandas, Rasterio, odc-stac, pystac-client, Pandas, Matplotlib) that monitors crop phenology and canopy moisture across five agricultural parcels (P01–P05) in Maringá, Paraná, during the 2025/2026 agricultural season using cloud-hosted Sentinel-2 Level-2A imagery from Microsoft Planetary Computer.

> Scope Note: This pipeline tracks parcel-level vegetation vigor (NDVI) and canopy moisture (Gao NDWI) under strict SCL cloud masking. Reported time-series metrics reflect usable satellite observations (valid_pixel_fraction >= 0.70) and should be interpreted alongside local agronomic management records.

## Key Results (Maringá Region — 2025/2026 Season)

- Parcels evaluated: 5 (P01–P05)
- Validated net ellipsoidal area: 261.9965 ha (planar check in EPSG:31982: 261.8491 ha)
- Sentinel-2 tiles & window: 22KCV and 22KDV (2025-10-01 to 2026-08-31, eo:cloud_cover < 35.0)
- Peak coverage date (5/5 usable parcels): 2026-01-26

![Peak Crop NDVI Map](outputs/figures/ndvi_peak_spatial_map.png)

## Method

1. Parcel Loading & CRS Validation: Loads data/raw/maringa_parcels.geojson, reprojects geometries to SIRGAS 2000 / UTM Zone 22S (EPSG:31982), and verifies geometry validity, non-nullness, and uniqueness of parcel_id (P01–P05).
2. STAC Query & Filtering: Queries Microsoft Planetary Computer STAC (sentinel-2-l2a) across tiles 22KCV and 22KDV for 2025-10-01 to 2026-08-31, keeping scenes with eo:cloud_cover < 35.0.
3. Daily Cube Loading & Radiometric Scaling: Loads B04, B08, B11, and SCL at 10 m resolution (groupby="solar_day") via odc.stac.load, applying OFFSET_DN = 1000.0 and SCALE_DN = 10000.0 while treating 0 as NaN.
4. Quality Control & Usability Thresholding: Masks pixels using Scene Classification Layer (SCL) restricted to [4, 5], computes valid_pixel_fraction per parcel and date, and flags is_usable where valid_pixel_fraction >= MIN_VALID_FRAC (0.70).
5. Indices, Peak Mapping & Export: Computes NDVI and Gao NDWI (mean and median per parcel), anchors the spatial peak map on 2026-01-26 (full 5/5 parcel coverage), and exports data/processed/parcel_phenology_timeseries_simple.csv along with three figures under outputs/figures/.

![NDVI Time Series](outputs/figures/ndvi_simple_timeseries.png)

![NDVI and NDWI Dual Series](outputs/figures/ndvi_ndwi_dual_timeseries.png)

## How to Run

1. Create a Python virtual environment (.venv) and install dependencies: pip install geopandas shapely rasterio affine pystac-client planetary-computer odc-stac numpy pandas matplotlib jupyter
2. Prepare the input data locally:
  - Place maringa_parcels.geojson inside data/raw/.
3. Run the notebook:
  - Open notebooks/01_ndvi_phenology_maringa.ipynb in Jupyter Notebook, JupyterLab, or VS Code and run all cells in order (01 to 05).
4. Check generated outputs:
  - Tabular phenology time series: data/processed/parcel_phenology_timeseries_simple.csv (date, parcel_id, area_ha, valid_pixel_fraction, is_usable, ndvi_mean, ndvi_median, ndwi_mean, ndwi_median)
  - Peak spatial NDVI map (5/5 coverage on 2026-01-26): outputs/figures/ndvi_peak_spatial_map.png
  - Parcel-level NDVI trajectory: outputs/figures/ndvi_simple_timeseries.png
  - Dual NDVI & Gao NDWI trajectory: outputs/figures/ndvi_ndwi_dual_timeseries.png

## Limitations & Responsible Use

- Planar vs. ellipsoidal area: Planar area_ha_calc computed in EPSG:31982 (261.8491 ha) differs slightly from the validated net ellipsoidal reference (261.9965 ha).
- Residual cloud-mask gaps: Full-extent spatial rasters can still display minor SCL-masked gaps outside parcel boundaries even on dates with full 5/5 parcel usability.
- STAC & cloud-cover dependency: Usable observation frequency depends on Planetary Computer STAC indexing and the eo:cloud_cover < 35.0 filter across tiles 22KCV and 22KDV.
- Remote sensing vs. field diagnosis: Vegetation and water indices capture canopy reflectance dynamics and should be combined with field scouting before agronomic decision-making.

## Repository Structure

```text
├── data/
│   ├── raw/            # maringa_parcels.geojson (EPSG:31982 parcel boundaries)
│   └── processed/      # parcel_phenology_timeseries_simple.csv
├── notebooks/
│   └── 01_ndvi_phenology_maringa.ipynb
├── outputs/
│   └── figures/        # ndvi_simple_timeseries.png, ndvi_ndwi_dual_timeseries.png, ndvi_peak_spatial_map.png
└── README.md
```

## Author

Eugênio Dias de Oliveira da Silva — Agronomist with experience in environmental licensing, rural extension, and geospatial analysis in Paraná, Brazil.
