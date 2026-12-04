# volcano-sbas-2d
# Multi-Temporal SBAS InSAR & 2D Deformation Decomposition: Mount Lewotobi Laki-Laki (2025–2026)

An end-to-end, reproducible Python workflow for monitoring multi-temporal volcanic ground deformation using Sentinel-1 Synthetic Aperture Radar (SAR) imagery, built on top of **PyGMTSAR**, **Xarray**, **Dask**, **rioxarray**, and **SNAPHU**. 

Developed and validated for **Mount Lewotobi Laki-Laki** (East Flores, Indonesia) during its prolonged Level IV (*Awas*) eruptive crisis from **June 2025 to June 2026**, this pipeline processes both **Ascending** and **Descending** orbital geometries, aligns them spatio-temporally, and decomposes Line-of-Sight (LOS) displacements into pure **Vertical (Up/Down)** and **Horizontal (East–West)** components.

---

## Key Features

- **Cloud-Ready Execution (Google Colab):** Includes automated environment setup for GMTSAR/PyGMTSAR and runtime wrappers to resolve Dask/Xarray NetCDF multithreading and memory bottlenecks.
- **Resilient ASF Data Querying:** Implements monthly chunked queries with deduplication and dominant burst/subswath selection to handle incomplete responses from the Alaska Satellite Facility (ASF) API.
- **PS-Weighted SBAS Processing:** Combines Persistent Scatterer (PS) amplitude dispersion weighting, 30 m multilooking, SNAPHU statistical-cost phase unwrapping, and topographic/orbital/incidence-angle regression detrending.
- **Dual-Orbit Alignment & 2D LOS Decomposition:** Spatially and temporally interpolates Ascending time series onto the Descending reference grid/epochs, isolating 7,141 mutually coherent pixels to solve for Vertical ($U$) and East–West ($E$) displacement rates.
- **Eruption Catalog Integration:** Automatically overlays official eruption timestamps (PVMBG / MAGMA Indonesia) onto cumulative deformation time-series plots and exports publication-ready maps, CSV statistics, and NetCDF data cubes.

---

## Dataset & Study Area

- **Target Volcano:** Mount Lewotobi Laki-Laki, East Flores Regency, East Nusa Tenggara, Indonesia (`~122.768° E, 8.535° S`).
- **Observation Window:** June 2025 – June 2026.
- **SAR Imagery:** Sentinel-1A Level-1 Single Look Complex (SLC) bursts, VV polarization, Interferometric Wide Swath (`IW1`):
  - **Descending Orbit:** 32 acquisitions (`2025-06-08` to `2026-06-27`, heading `-168.0°`, mean incidence angle `35.99°`).
  - **Ascending Orbit:** 26 acquisitions (`2025-06-12` to `2026-06-07`, heading `-12.0°`, mean incidence angle `31.66°`).
- **Auxiliary Data:** Copernicus 30 m DEM, ESA Precise Orbit Ephemerides (`POEORB`), and PVMBG/MAGMA Indonesia eruption records.

---

## Workflow Overview

The notebook (`lewotobi_sbas_2d_deformation.ipynb`) is structured into 8 sequential stages:

1. **Setup:** Installs `pygmtsar` and GMTSAR binaries on Google Colab, configures Dask synchronous/compute wrappers, and initializes a distributed Dask client.
2. **Parameters:** Defines study dates, coherence threshold, detrending flags, satellite headings, GeoJSON Area of Interest (AOI), eruption timestamps, and secure `getpass` credential prompts for NASA Earthdata/ASF.
3. **SBAS Orbit Processing (`process_orbit`):** Searches and downloads SLC bursts, precise orbits, and DEM; performs sub-pixel coregistration, geocoding, 12-day temporal baseline pairing, PS-weighted multilook interferogram generation, SNAPHU unwrapping, detrending, and least-squares LOS inversion.
4. **Dual-Orbit Execution & QC:** Executes SBAS independently for Descending (`D`) and Ascending (`A`) tracks and outputs mean coherence and valid-pixel mask diagnostics (`qc_koherensi.png`).
5. **Spatio-Temporal Alignment:** Reprojects both stacks to `EPSG:4326`, clips to the AOI, interpolates Ascending grids and epochs onto Descending dates, zero-references both series to `2025-06-08`, and extracts the valid pixel intersection.
6. **2D Decomposition & Velocity Estimation:** Solves the $2 \times 2$ LOS geometry matrix (assuming negligible North–South sensitivity, $N \approx 0$) for Vertical ($U$) and East–West ($E$) displacements, computes per-pixel linear regression rates ($\text{mm/yr}$), and exports NetCDF files.
7. **Visualization & Statistics:** Generates spatial velocity maps, epoch-by-epoch cumulative displacement maps, summary CSV tables (min, max, mean, std), eruption-annotated time-series charts, and optional point-of-interest (POI) time series.
8. **Consistency Validation & Archiving:** Computes cross-orbit LOS residuals ($A - D$) for quality assessment and packages all figures and tables into downloadable `.zip` archives.

---

## Configuration Parameters

All key processing parameters are centralized in **Section 2** of the notebook:

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `START`, `STOP` | `'2025-06-01'`, `'2026-07-30'` | SAR search and processing date window |
| `COH_MIN` | `0.2` | Minimum mean temporal coherence threshold for pixel masking |
| `DETREND` | `True` | Applies regression detrending against topography, incidence angle, and coordinates |
| `PROC_BUFFER` | `0` | Spatial buffer around the AOI polygon (in degrees) |
| `HEADING_A`, `HEADING_D` | `-12.0`, `-168.0` | Satellite azimuth headings (degrees clockwise from North) |
| `SIGN_LOS` | `1` | LOS sign convention (`1` = positive toward satellite) |
| `POI_LON`, `POI_LAT` | `None`, `None` | Optional coordinates for single-pixel time-series extraction |

---

## Getting Started

### Prerequisites
- A free **NASA Earthdata / Alaska Satellite Facility (ASF)** account to download Sentinel-1 SLC data.
- **Google Colab** (recommended, High-RAM runtime preferred) or a local Linux environment with Python 3.10+, GMTSAR, and SNAPHU installed.

### Usage
1. Clone this repository or upload `lewotobi_sbas_2d_deformation.ipynb` to Google Colab.
2. Run **Section 1 (Setup)** to automatically install dependencies and configure the environment.
3. In **Section 2 (Parameters)**, enter your NASA Earthdata/ASF username and password when prompted by `getpass` (credentials are never stored in the notebook).
4. Run all subsequent cells from top to bottom. All outputs are saved automatically to the `hasil_lewotobi/` directory.

---

## Output Files (`hasil_lewotobi/`)

- `deformasi_kumulatif_mm.nc` — Multi-temporal NetCDF cube containing `D_los`, `A_los`, `vertikal`, and `timur` cumulative displacements ($\text{mm}$).
- `laju_mm_per_tahun.nc` — Spatial linear velocity grids ($\text{mm/yr}$) for all four components.
- `peta_laju.png` — 4-panel velocity map (LOS Descending, LOS Ascending, Vertical, East–West).
- `peta_YYYY-MM-DD.png` — Cumulative displacement maps for each common acquisition epoch.
- `qc_koherensi.png` — Mean coherence and binary mask maps for Descending and Ascending tracks.
- `statistik_*.csv` & `*.png` — Per-epoch summary statistics and time-series plots marked with eruption events.

---

## Citation & Acknowledgments

If you use this workflow or adapt it for your research, please cite:

> Bashirah, M. N. (2026). *Estimasi Deformasi Gunung Api Lewotobi Laki-Laki Menggunakan Metode Small Baseline Subset (SBAS) Berbasis Citra Sentinel-1 Periode Juni 2025–Juni 2026* [Undergraduate Thesis]. Department of Geophysics, Universitas Hasanuddin, Makassar, Indonesia.

**Acknowledgments:**
- Built using [PyGMTSAR](https://github.com/AlexeyPechnikov/pygmtsar) by Alexey Pechnikov and [GMTSAR](https://topex.ucsd.edu/gmtsar/).
- Contains modified Copernicus Sentinel-1 data (2025–2026) accessed via the [Alaska Satellite Facility (ASF)](https://search.asf.alaska.edu/).
- Eruption chronology sourced from [MAGMA Indonesia](https://magma.esdm.go.id/), Center for Volcanology and Geological Hazard Mitigation (PVMBG), Geological Agency of Indonesia.
````[cite: 78, 81, 87, 105, 110, 118]
