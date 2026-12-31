# NDVI and NDMI Crop Monitoring in Maringá, Brazil

Sentinel-2 time series for five anonymized agricultural parcels (P01–P05), from October 2025 to August 2026, built with Python.

**Stack:** GeoPandas, Rasterio, odc-stac, pystac-client, NumPy, pandas, SciPy and Matplotlib.

## Results

![High-vigor periods per parcel](outputs/figures/ndvi_peaks.png)

- All five parcels show two vegetation cycles.
- First cycle: maximum smoothed NDVI of 0.92–0.95, with high-vigor periods between late December and late February.
- Second cycle: maximum of 0.89–0.92, with high-vigor periods between April and early July.
- Parcels differ in timing. In the first cycle, P04 reaches its high-vigor period first and P02 last.
- 281 of 545 parcel-date records passed the quality filter (109 acquisition dates).

Crop types have not been verified in the field, so the cycles are not attributed to specific crops.

![NDVI and NDMI time series](outputs/figures/ndvi_ndmi_dual_timeseries.png)

## Method

1. Search Sentinel-2 L2A scenes on Microsoft Planetary Computer (tiles 22KCV and 22KDV, scene cloud cover below 80%).
2. Apply the reflectance offset and keep vegetation and bare soil pixels (SCL classes 4 and 5).
3. Apply a 20 m inner buffer to each parcel and keep dates with at least 70% valid pixels.
4. Compute NDVI and NDMI (Gao's NDWI, stored as `ndwi` in the code). B11 is resampled from 20 m to 10 m with bilinear interpolation.
5. For high-vigor periods, resample median NDVI to 5-day steps, interpolate, smooth (Savitzky-Golay) and select the stretch at or above 95% of each cycle maximum.

The time series figure shows parcel means. The high-vigor analysis uses medians.

## Limitations

- Period start and end dates come from an interpolated 5-day series and are approximate.
- The 95% threshold is a methodological choice, and period length is sensitive to it.
- Gray areas mark more than 15 days without usable observations. `(*)` marks a period that includes such a gap.
- Cloud or shadow residue may remain in some observations.
- Results have not been validated with field data. Combine the indices with field scouting and management records before making agronomic decisions.

## Repository structure

```text
├── notebooks/ndvi_phenology_maringa_en.ipynb
├── outputs/figures/
├── requirements.txt
└── README.md
```

## How to run

Parcel boundaries are **not included**. The saved outputs in the notebook can be viewed without them.

To run the analysis on your own areas, create `data/raw/maringa_parcels.geojson` with five polygons and a unique `parcel_id` field. The CRS, satellite tiles and dates are set for this study area, so adjust them for other locations.

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab notebooks/ndvi_phenology_maringa_en.ipynb
```

## Data

Contains modified Copernicus Sentinel data (2025–2026), accessed through Microsoft Planetary Computer.

## Author

**Eugênio Dias de Oliveira da Silva** – Agronomist with experience in environmental licensing, rural extension and geospatial analysis in Paraná, Brazil.
[GitHub](https://github.com/eugeniodiass)