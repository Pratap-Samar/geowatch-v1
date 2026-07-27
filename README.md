# 🌍 GeoWatch V1

### Mining Impact Analysis using Google Earth Engine

> A geospatial analysis project that combines satellite imagery, vegetation indices, and AI-generated land-cover data to evaluate environmental change around a mining site. This repository contains a complete environmental change analysis workflow built using Google Earth Engine and Google Colab.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-Enabled-green)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Compatible-orange)
![Status](https://img.shields.io/badge/Status-Version%201-success)

---

# Overview

GeoWatch is an environmental monitoring project designed to analyze vegetation and land-cover changes using freely available satellite imagery.

Version 1 focuses on a case study of the **Zawar Zinc Mine (Udaipur, Rajasthan)** by comparing environmental conditions between the **2019** and **2024** dry seasons.

Instead of relying on a single metric, GeoWatch combines:

- Sentinel-2 vegetation analysis (NDVI)
- Dynamic World AI-generated land-cover classification
- Confidence-aware filtering
- Comparison with a nearby reference area
- Visual validation against satellite imagery

to produce a more reliable and explainable assessment of environmental change.

This repository contains the complete analysis pipeline implemented in a Google Colab notebook.

---

# Why GeoWatch?

Environmental change is complex, and no single dataset tells the complete story.

GeoWatch combines multiple independent sources of evidence to produce a more interpretable assessment while remaining transparent about uncertainty. Rather than attempting to directly detect mining activity, the workflow identifies environmental changes and provides contextual evidence for interpretation.

---

# Project Highlights

- End-to-end geospatial analysis workflow built with Google Earth Engine
- Multi-temporal Sentinel-2 satellite analysis
- Seasonal vegetation assessment using NDVI
- AI-generated land-cover classification with Dynamic World
- Confidence-aware land-cover filtering
- Mine vs. reference area comparison
- Interactive maps and statistical summaries
- Visual validation using Sentinel-2 imagery
- Fully reproducible Google Colab notebook

---

# Study Area

| Item               | Details                                    |
| ------------------ | ------------------------------------------ |
| **Location**       | Zawar Zinc Mine, Udaipur, Rajasthan, India |
| **Mine Area**      | 500 m buffer around mapped mine footprint  |
| **Reference Area** | Nearby 500 m comparison zone               |
| **Study Years**    | 2019 and 2024                              |
| **Season**         | October – March (Dry Season)               |

Using the same seasonal window for both years reduces seasonal vegetation differences and improves comparability.

---

# Data Sources

| Dataset                        | Purpose                                |
| ------------------------------ | -------------------------------------- |
| Sentinel-2 Surface Reflectance | Vegetation analysis and RGB imagery    |
| Dynamic World V1               | AI-generated land-cover classification |
| OpenStreetMap                  | Approximate mine footprint             |
| Google Earth Engine            | Cloud-based geospatial processing      |

---

# Technologies Used

- Python
- Google Earth Engine
- Google Colab / Jupyter Notebook
- Geemap
- Pandas
- NumPy
- Matplotlib
- Sentinel-2 Surface Reflectance
- Dynamic World V1

---

# Methodology

The workflow follows a structured approach designed to improve result reliability while minimizing seasonal bias.

```text
Sentinel-2 Imagery
        │
        ▼
Cloud & Shadow Masking
        │
        ▼
Seasonal Median Composite
        │
        ├──────────────┐
        ▼              ▼
      NDVI      Dynamic World
        │              │
        └──────┬───────┘
               ▼
Confidence Filtering
               ▼
Mine vs Reference Comparison
               ▼
Visual Validation
               ▼
Maps • Charts • Statistics
```

## Key Design Decisions

- Compared the mine area with a nearby reference area instead of interpreting the mine in isolation.
- Used the same dry-season period (October–March) for both years.
- Applied cloud and shadow masking before analysis.
- Used NDVI to measure vegetation condition rather than mining activity.
- Used Dynamic World for land-cover analysis.
- Applied a confidence threshold of **0.45** after empirical evaluation.
- Validated observations against Sentinel-2 RGB imagery before interpretation.

For the complete engineering rationale behind these decisions, see **DECISIONS.md**.

---

# Results

## NDVI Analysis

<img width="507" height="396" alt="Average NDVI Statistics" src="https://github.com/user-attachments/assets/5286420a-c428-43d1-93d9-3e19c40f0846" />


Interpretation:

> NDVI measures vegetation greenness between the two study years. Positive values generally indicate vegetation recovery, while negative values indicate vegetation decline.

---

## Land-Cover Analysis

<img width="424" height="416" alt="Land-Cover Statistics Table" src="https://github.com/user-attachments/assets/af36561a-da79-4d50-b4a1-1693ce83320e" />

Interpretation:

> Dynamic World identifies land-cover categories and their changes over time. Comparing the mine area with a nearby reference area helps distinguish localized changes from broader regional or seasonal variations.

---

## Confidence Analysis

<img width="464" height="187" alt="mean class prob" src="https://github.com/user-attachments/assets/c22ed4fa-88d3-4910-837e-09af302eae82" />

Interpretation:

> Summary statistics of the Dynamic World mean class probability for each study area and year. Higher values indicate greater confidence in the assigned land-cover class.

---

<img width="1189" height="985" alt="Confidence Histogram" src="https://github.com/user-attachments/assets/1bec4fc5-7b0f-4172-9170-e316d3aad14d" />

Interpretation:

> The confidence histogram shows the distribution of Dynamic World confidence values used to select the final confidence threshold of **0.45**.

---

## Mine vs. Reference Comparison

<img width="1281" height="196" alt="Mine vs Reference Comparison Table" src="https://github.com/user-attachments/assets/95b919d5-6907-4ce6-98b0-be2c30a0769f" />

Interpretation:

> Comparing the mine area with a nearby reference area provides context for observed changes. Similar patterns in both regions may reflect broader environmental conditions, while differences unique to the mine area may indicate localized impacts requiring further investigation.

---

# Results Gallery

## Sentinel-2 RGB (2019)

<img width="994" height="455" alt="Sentinel-2 RGB 2019" src="https://github.com/user-attachments/assets/d93626b9-0252-4ffc-9942-3c770ebb3305" />

---

## Sentinel-2 RGB (2024)

<img width="1006" height="380" alt="Sentinel-2 RGB 2024" src="https://github.com/user-attachments/assets/b1fe2628-92f3-4e91-992a-274eeb2e415d" />

---

## NDVI Difference Map

<img width="835" height="412" alt="NDVI Change 2024-2019" src="https://github.com/user-attachments/assets/b472f101-5c28-401f-9304-2e41a684e0a1" />

---

## Dynamic World Classification (2019)

<img width="963" height="497" alt="Dynamic World 2019" src="https://github.com/user-attachments/assets/7c0041db-a40f-491d-8004-4a67be887dcf" />

---

## Dynamic World Classification (2024)

<img width="921" height="385" alt="Dynamic World 2024" src="https://github.com/user-attachments/assets/87e2387b-54ae-43de-b696-c8d4101def96" />

---

## Dynamic World Confidence Map

<img width="841" height="461" alt="Mean class probability 2024" src="https://github.com/user-attachments/assets/10ed26fb-fcc4-48af-b111-0ea93e9f2444" />

---

## Dynamic World Mine Zone Comparison

<img width="1089" height="590" alt="Dynamic World Mine Zone Bar Chart" src="https://github.com/user-attachments/assets/9205a1a6-0ce8-4b13-935d-66f56b81fc3c" />

---


# Key Findings

| Finding                            | Result                                                                                                      |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Average NDVI Change                | Mine: **+0.115**, Reference: **+0.129**                                                                     |
| Dominant Land-Cover Transition     | Significant increase in **Trees** within both study areas (Mine: **+0.328 km²**, Reference: **+0.129 km²**) |
| Confidence Threshold               | **0.45**                                                                                                    |
| Pixel Retention                    | Mine (2024): **27.4%**, Reference (2024): **18.3%**                                                         |
| Largest Excess Change vs Reference | **Trees (+0.200 km²)** and **Built area (+0.014 km²)** within the mine zone                                 |

---

# Limitations

- The mine footprint is derived from OpenStreetMap and is intended for proof-of-concept analysis.
- Dynamic World classifications are probabilistic model outputs and may contain uncertainty.
- NDVI measures vegetation condition and should not be interpreted as direct evidence of mining activity.
- Results are based on two seasonal snapshots (2019 and 2024) rather than continuous monitoring.

---

# Conclusion

GeoWatch V1 demonstrates an end-to-end workflow for environmental change analysis using open satellite datasets and Google Earth Engine.

By combining spectral vegetation analysis, AI-generated land-cover classification, confidence filtering, and reference-area comparison, the project provides a transparent and reproducible approach to interpreting environmental change.

The workflow demonstrates practical skills in remote sensing, geospatial data processing, satellite imagery analysis, data visualization, and reproducible scientific workflows.

---

# Running the Project

## Requirements

- Python 3.11+
- Google Earth Engine account
- Google Colab or Jupyter Notebook

Install dependencies:

```bash
pip install -r requirements.txt
```

Authenticate Google Earth Engine:

```python
import ee

ee.Authenticate()
ee.Initialize(project="YOUR_PROJECT_ID")
```

Run the notebook from top to bottom to reproduce the complete analysis.

---

# Acknowledgements

- Google Earth Engine
- ESA Sentinel-2 Mission
- Dynamic World Dataset
- OpenStreetMap Contributors
