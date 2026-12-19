# FloodCast – Deep Learning Flood Prediction for Darbhanga, Bihar

A proof-of-concept developed at **BISAG-N** (Bhaskaracharya National Institute for Space Applications and Geo-informatics, MeitY, Govt. of India) that forecasts flood-prone areas **before** flooding occurs, using satellite, terrain and weather data.

> **Note:** This repository contains **results only** (outputs, figures, metrics, reference flood dates). The source code, trained models and datasets are not published here.

**Area of interest:** Darbhanga district, Bihar, India (17 talukas)
**Question answered:** *when, where and how much* will it flood, given a date as input.

---

## Approach at a glance

The project was executed in milestones, each increasing spatial detail and forecast horizon.

| Milestone | Scale | Forecast | Model family |
|---|---|---|---|
| 1 | Pixel-level inundation map | Single date | U-Net (image segmentation) |
| 2 | Taluka (sub-district) level | 15-day outlook | CNN (spatial) + Bi-LSTM (temporal) |
| 3–5 | Village → state / multi-state | 15-day outlook | Planned |

### Milestone 1 – U-Net flood mapping
- Multi-channel input combining radar satellite imagery (Sentinel-1 SAR), terrain, soil and rainfall.
- Ground truth flood masks derived from SAR imagery, trained on several historic flood years.
- Output: a binary flood / non-flood mask for the district.
- Designed to run on low-resource, standard machines.

### Milestone 2 – Two-phase hybrid framework
1. **Phase 1 – Static susceptibility (CNN).** Terrain and land-surface layers (elevation, slope, curvature, flow accumulation, wetness/ruggedness/position indices, soil, land use, soil moisture) are learned against a curated flood / non-flood inventory to produce a five-level hazard map (Very Low → Very High), aggregated per taluka.
2. **Phase 2 – Dynamic forecasting (Bi-LSTM).** Rolling windows of daily weather (precipitation, humidity, temperature, cloud, soil moisture, etc.) are combined with the Phase 1 susceptibility to predict Low / Moderate / High flood risk per taluka over 15 days.
3. **Fusion.** Spatial susceptibility and temporal probability are blended into one risk score, producing colour-coded taluka alert maps.

Full methodology is described in the accompanying paper: *"Deep Learning-Based Flood Hazard Assessment Using CNN and Bi-LSTM in Darbhanga District, Bihar"* (Munjiyasara, Patel, Shah, Darji, Vyas — under review, J. Applied Life Sciences and Environment).

---

## Results

| Model | Headline result |
|---|---|
| U-Net (Milestone 1) | ~90% accuracy, F1 ≈ 0.92, IoU ≈ 0.85 |
| CNN / RNN susceptibility (Milestone 2) | Validation AUC ≈ 0.91 / 0.92 |
| Bi-LSTM 15-day taluka forecast | ~82–84% accuracy |

Predictions were validated against historic flood events (2014–2024), SAR-derived inundation and news reports.

### What's in this repo

| Path | Contents |
|---|---|
| `Final_output.png` | Final taluka-level alert output |
| `Output of model/` | U-Net prediction outputs (e.g. 20 vs 100 epochs, with/without DEM, improved variant) |
| `model_accuracy/accuracy.txt` | Evaluation metrics for the U-Net + DEM variant |
| `historical_flood_dates/` | Reference flood-event records for Darbhanga used for validation |
| `DRNN.jpg`, `LSTM.jpg` | Architecture diagrams of the temporal models |
| `Flood_Prediction_BISAG-N_29_Jun.pptx` | Project presentation (pipeline, results, roadmap) |

---

## Tech stack (high level)
Python · TensorFlow/Keras · PyTorch · NumPy/Pandas · Rasterio · GDAL · GeoPandas · QGIS · SNAP

## Team
BISAG-N interns **Devik Shah, Snehal Darji, Roshan Patel, Brijesh Munjiyasara**, guided by **Vijay Singh** and **Yagnesh Vyas**.

## Roadmap
Village-level prediction, additional land-cover inputs (deforestation, tree cover), and state / multi-state coverage.

## License / usage
Results are shared for demonstration purposes. Contact the authors / BISAG-N for code, data or collaboration.
