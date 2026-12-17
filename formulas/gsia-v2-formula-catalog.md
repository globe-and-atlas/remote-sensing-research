# Global Spectral Index Atlas Method-Specification Catalog (schema v2.0)

- **Release audit:** 2026-12-08
- **Registry:** 24 capability families comprising 91 governed method specifications across 12 domains
- **Formula schema:** 2.0
**Audited Atlas source:** [`0dbbace753cc4e7a2e1a3c57283413bbd1f2123c`](https://github.com/globe-and-atlas/limn-atlas/commit/0dbbace753cc4e7a2e1a3c57283413bbd1f2123c)

This is the human-readable companion to the machine-readable [`gsia_preprint_v4.9_status_supplement_2026-12-17.csv`](../preprint/gsia_preprint_v4.9_status_supplement_2026-12-17.csv). The CSV is authoritative. This file is generated from it so the formulas, maturity states, method roles, and limits remain synchronized.

GSIA is a registry of governed environmental remote-sensing method specifications. The 91-record count is inventory, not a claim of 91 unique band combinations, scientifically unprecedented equations, or validated detectors. A formula can be useful as a screening feature or research hypothesis without establishing target specificity, causal attribution, concentration, risk, or regulatory status.

## How to read the records

- **Proposed formula or workflow** states the full research specification, including operators or calibration that may not yet be implemented.
- **Implemented or retained legacy formula** states what currently runs, or what is preserved for traceability after retirement.
- **M1** means formula specified; **M2** means executable but not live; **M3** means demonstrated in the Atlas interface.
- **M3 is not validation.** Every record in this release remains below V1 independent evaluation.
- **Contribution classes are provisional.** C1, C2, and C3 describe the intended contribution; they do not establish scientific priority.
- **Method roles organize families.** Primary, variant, component, reference, research-model, and retired are catalog roles, not performance rankings.

## Release inventory

| Dimension | Distribution |
|---|---|
| Maturity | 16 M3; 37 M2; 38 M1 |
| Method roles | 15 primary; 10 variant; 12 component; 1 reference; 51 research-model; 2 retired |
| Contribution classes | 68 C1; 22 C2; 1 C3, all provisional |
| Independent validation | 0 V1; 0 V2 |

## Record index

| # | Record | Capability family | Role | Maturity | Formula status |
|---:|---|---|---|---|---|
| 1 | [BH-DFSI](#bh-dfsi) - Burned Hillside Surface Context Score | Fire Effects & Recovery | primary | M3 | Live screening proxy |
| 2 | [SF-EII](#sf-eii) - Canopy Moisture Deficit Calibration Specification | Fuel Moisture Context | retired | M1 | Rebuild required |
| 3 | [LFMPI](#lfmpi) - Live Fuel Moisture Deficit Proxy | Fuel Moisture Context | primary | M3 | Live screening proxy |
| 4 | [PSHRI](#pshri) - Post-Fire Soil Hydrophobicity Risk Index | Fire Effects & Recovery | research-model | M1 | Formula specified; not implemented in Atlas |
| 5 | [BSMTI](#bsmti) - Burn Severity Mineralogy Transition Index | Fire Effects & Recovery | research-model | M1 | Formula specified; not implemented in Atlas |
| 6 | [SACI](#saci) - UV Absorbing Aerosol Context | Smoke & Extreme Fire Behavior | reference | M3 | Live screening proxy |
| 7 | [PCSII](#pcsii) - Thermal–Aerosol Pyroconvection Context | Smoke & Extreme Fire Behavior | research-model | M1 | Formula specified; not implemented in Atlas |
| 8 | [PETI](#peti) - Phytoplankton Bloom Context Proxy | Aquatic Blooms & Pigments | primary | M3 | Live screening proxy |
| 9 | [CSRC](#csrc) - Surface Scum Context Composite | Aquatic Blooms & Pigments | variant | M3 | Live screening proxy |
| 10 | [SWRI](#swri) - Sewage-Water Release Index | Water Condition & Plumes | research-model | M2 | Executable but non-live |
| 11 | [DWCI](#dwci) - Drinking Water Catchment Injury Index | Water Condition & Plumes | research-model | M2 | Executable but non-live |
| 12 | [RRFI](#rrfi) - Riparian Dry-Bare Context Composite | Riparian & Floodplain Condition | variant | M2 | Executable but non-live |
| 13 | [EPDI](#epdi) - Bare-Surface and Water-Turbidity Context | Water Condition & Plumes | primary | M2 | Executable but non-live |
| 14 | [RDOCI](#rdoci) - CDOM Spectral-Slope Research Specification | Water Condition & Plumes | research-model | M1 | Retrieval workflow required |
| 15 | [CTPSTI](#ctpsti) - Phytoplankton Pigment Contrast Feature | Aquatic Blooms & Pigments | component | M1 | Formula specified; not implemented in Atlas |
| 16 | [DTPSI](#dtpsi) - Dam Thermal Plume Stratification Index | Water Condition & Plumes | research-model | M1 | Formula specified; not implemented in Atlas |
| 17 | [GMCPI](#gmcpi) - Glacial Meltwater Chemistry Proxy Index | Water Condition & Plumes | research-model | M2 | Executable but non-live |
| 18 | [FCLI](#fcli) - Floodplain SWIR-Vegetation Context | Riparian & Floodplain Condition | primary | M2 | Executable but non-live |
| 19 | [HABSDI](#habsdi) - HAB Species-Level Discrimination Index | Aquatic Blooms & Pigments | research-model | M1 | Formula specified; not implemented in Atlas |
| 20 | [SMPDI](#smpdi) - Floating-Material Spectral Contrast | Floating & Surface Material | primary | M2 | Executable but non-live |
| 21 | [CBSDI](#cbsdi) - Coral Brightness Context Proxy | Coastal Habitat Condition | primary | M2 | Executable but non-live |
| 22 | [KCDSI](#kcdsi) - Floating or Shallow-Water Vegetation Context | Floating & Surface Material | variant | M3 | Live screening proxy |
| 23 | [OWSI](#owsi) - Oil-Related Surface Contrast Proxy | Floating & Surface Material | variant | M2 | Executable but non-live |
| 24 | [MDSPI](#mdspi) - Mangrove Dieback Spatial Pattern Index | Coastal Habitat Condition | research-model | M2 | Executable but non-live |
| 25 | [SGDCI](#sgdci) - Submarine Groundwater Discharge Chemistry Index | Water Condition & Plumes | research-model | M1 | Formula specified; not implemented in Atlas |
| 26 | [SPEI](#spei) - Seagrass Photosynthetic Efficiency Index | Coastal Habitat Condition | research-model | M2 | Executable but non-live |
| 27 | [CD-UAI](#cd-uai) - Coastal Water Turbidity Context | Water Condition & Plumes | variant | M3 | Live screening proxy |
| 28 | [MP-PDI](#mp-pdi) - Floating-Debris Candidate Feature | Floating & Surface Material | variant | M2 | Executable but non-live |
| 29 | [NPDefI](#npdefi) - Red-Edge and SWIR Crop Contrast Proxy | Crop & Soil Stress | primary | M3 | Live screening proxy |
| 30 | [SCSPI](#scspi) - Soil Compaction Spectral Proxy Index | Crop & Soil Stress | research-model | M2 | Executable but non-live |
| 31 | [APRI](#apri) - Crop Heat and Wetness Stress Specification | Crop & Soil Stress | research-model | M1 | Formula specified; not implemented in Atlas |
| 32 | [PDSDI](#pdsdi) - Crop Red-Edge and Dryness Context | Crop & Soil Stress | variant | M3 | Live screening proxy |
| 33 | [CCTTI](#cctti) - Single-Scene Cover Greenness and Bare-Soil Contrast | Agricultural Management | primary | M3 | Live screening proxy |
| 34 | [IWUEI](#iwuei) - Irrigation Water Use Efficiency Index | Agricultural Management | research-model | M1 | Formula specified; not implemented in Atlas |
| 35 | [WDA-CSI](#wda-csi) - Wetland-Agriculture Edge Context | Riparian & Floodplain Condition | variant | M3 | Live screening proxy |
| 36 | [TRSI](#trsi) - Tailings River Shock Index | Water Condition & Plumes | research-model | M2 | Executable but non-live |
| 37 | [TDR-ASI](#tdr-asi) - Mining Iron-SWIR Context Proxy | Mining Surfaces & Risk | primary | M2 | Executable but non-live |
| 38 | [AMDPHI](#amdphi) - AMD Iron-Mineral Calibration Specification | Mining Surfaces & Risk | retired | M1 | Rebuild required |
| 39 | [TDSII](#tdsii) - Tailings Change-Risk Calibration Model | Mining Surfaces & Risk | research-model | M1 | Calibrated model required |
| 40 | [REESAI](#reesai) - Rare Earth Element Surface Anomaly Index | Mining Surfaces & Risk | research-model | M1 | Formula specified; not implemented in Atlas |
| 41 | [CCRBI](#ccrbi) - Coal Combustion Residue Bioaccumulation Index | Mining Surfaces & Risk | research-model | M2 | Executable but non-live |
| 42 | [HLPII](#hlpii) - Heap Leach Pad Integrity Index | Mining Surfaces & Risk | research-model | M1 | Formula specified; not implemented in Atlas |
| 43 | [IERPI](#ierpi) - Industrial Effluent River Plume Index | Water Condition & Plumes | research-model | M2 | Executable but non-live |
| 44 | [EC-ACI](#ec-aci) - Urban Canopy-Loss & Dry-Surface Context Index | Urban Surface Condition | primary | M3 | Live screening proxy |
| 45 | [HSAI](#hsai) - Low-Vegetation Bare-Surface Context | Urban Surface Condition | component | M3 | Live screening proxy |
| 46 | [SPSRI](#spsri) - Solar Panel Soiling Remote Index | Urban Surface Condition | research-model | M2 | Executable but non-live |
| 47 | [UCIEI](#uciei) - Urban Cool Infrastructure Effectiveness Index | Urban Surface Condition | research-model | M1 | Formula specified; not implemented in Atlas |
| 48 | [PCADI](#pcadi) - Dark Paved-Surface Context | Urban Surface Condition | component | M3 | Live screening proxy |
| 49 | [CSDEI](#csdei) - Construction Site Silica Dust Emission Index | Urban Surface Condition | research-model | M1 | Formula specified; not implemented in Atlas |
| 50 | [LFGVI](#lfgvi) - Landfill Vegetation-Stress Context | Landfill Surface Context | component | M2 | Executable but non-live |
| 51 | [LRD-VSI](#lrd-vsi) - Vegetation-Moisture Anomaly Context | Landfill Surface Context | component | M2 | Executable but non-live |
| 52 | [TT-API](#tt-api) - Wet Exposed-Peat Context | Permafrost & Peat Change | component | M3 | Live screening proxy |
| 53 | [TPERI](#tperi) - Thermokarst Pond-Edge Context | Permafrost & Peat Change | component | M2 | Executable but non-live |
| 54 | [PCEI](#pcei) - Low-Greenness Dry-Surface Contrast | Permafrost & Peat Change | primary | M3 | Live screening proxy |
| 55 | [SABSI](#sabsi) - Bright-Snow Red-Green Context | Snow Pigment Context | primary | M2 | Executable but non-live |
| 56 | [FGDCI](#fgdci) - Frozen Ground Dielectric Change Index | Permafrost & Peat Change | research-model | M2 | Executable but non-live |
| 57 | [MEPSI](#mepsi) - Open Shallow-Water Pond Context | Wetland Gas Surface Context | component | M2 | Executable but non-live |
| 58 | [ALSI](#alsi) - Active Layer Depth Thermal-Spectral Composite | Permafrost & Peat Change | research-model | M1 | Formula specified; not implemented in Atlas |
| 59 | [PDCSI](#pdcsi) - Canopy Red-Edge Ratio Contrast | Forest Canopy Condition | primary | M2 | Executable but non-live |
| 60 | [LISI](#lisi) - Canopy NIR/SWIR Structural Contrast | Forest Canopy Condition | variant | M2 | Executable but non-live |
| 61 | [UBCDI](#ubcdi) - Understory vs. Canopy Burn Discrimination Index | Fire Effects & Recovery | research-model | M2 | Executable but non-live |
| 62 | [FEDGI](#fedgi) - Forest Edge Degradation Gradient Index | Forest Disturbance & Carbon | research-model | M2 | Executable but non-live |
| 63 | [SLSDI](#slsdi) - Forest Canopy-Gap Context Specification | Forest Disturbance & Carbon | research-model | M2 | Executable but non-live |
| 64 | [ETCSI](#etcsi) - Emergent Tree Crown Stress Index | Forest Canopy Condition | research-model | M1 | Formula specified; not implemented in Atlas |
| 65 | [BSCMCI](#bscmci) - Biological Soil Crust Multi-Condition Index | Dryland Surface Processes | research-model | M1 | Formula specified; not implemented in Atlas |
| 66 | [SBCI](#sbci) - Sabkha Brine Chemistry Index | Dryland Surface Processes | research-model | M1 | Formula specified; not implemented in Atlas |
| 67 | [CSCAI](#cscai) - Caliche Surface Carbonate Accumulation Index | Dryland Surface Processes | research-model | M1 | Formula specified; not implemented in Atlas |
| 68 | [DEFPI](#defpi) - Dust Emission Flux Proxy Index | Dryland Surface Processes | research-model | M1 | Formula specified; not implemented in Atlas |
| 69 | [DLPEHI](#dlpehi) - Sparse-Vegetation and Bare-Soil Dryland Context | Dryland Surface Processes | component | M2 | Executable but non-live |
| 70 | [AIBEAI](#aibeai) - Arroyo Incision and Bank Erosion Activity Index | Dryland Surface Processes | research-model | M2 | Executable but non-live |
| 71 | [PWTDI](#pwtdi) - Peatland Water-Table Calibration Model | Wetland Hydrology | research-model | M2 | Field calibration required |
| 72 | [MHSSP](#mhssp) - Open Anoxic-Surface Context Proxy | Wetland Gas Surface Context | component | M2 | Executable but non-live |
| 73 | [TFIDI](#tfidi) - Single-Date Tidal-Zone Wetness Context | Wetland Hydrology | component | M2 | Executable but non-live |
| 74 | [WDPTZI](#wdptzi) - Peat Moisture Transition Proxy | Wetland Hydrology | component | M2 | Executable but non-live |
| 75 | [IPVSI](#ipvsi) - Dense-Canopy Red-Edge Ratio Context | Wetland Vegetation Structure | primary | M2 | Executable but non-live |
| 76 | [WVTDI](#wvtdi) - Wetland Vegetation-Water Balance Context | Wetland Vegetation Structure | variant | M2 | Executable but non-live |
| 77 | [CMSTI](#cmsti) - Clay-Mineral Absorption-Position Model | Hyperspectral Materials | research-model | M1 | Spectral fitting required |
| 78 | [MPSSFI](#mpssfi) - Methane Matched-Filter Research Specification | Atmospheric Methane & Carbon | research-model | M1 | Atmospheric retrieval required |
| 79 | [AFCDI](#afcdi) - Chrysotile Absorption-Contrast Specification | Hyperspectral Materials | research-model | M1 | Formula specified; not implemented in Atlas |
| 80 | [SCFGOSI](#scfgosi) - Soil Carbon Functional Group Oxidation State Index | Hyperspectral Materials | research-model | M1 | Formula specified; not implemented in Atlas |
| 81 | [REENBI](#reenbi) - REE Neodymium Band-Depth Feature | Hyperspectral Materials | research-model | M1 | Continuum-removal specification |
| 82 | [EPCASE](#epcase) - EnMAP Porphyry Cu Alteration Sequence Index | Hyperspectral Materials | research-model | M1 | Formula specified; not implemented in Atlas |
| 83 | [DPCCI](#dpcci) - DESIS Phycocyanin Column Concentration Index | Aquatic Blooms & Pigments | research-model | M1 | Formula specified; not implemented in Atlas |
| 84 | [PFTIB](#pftib) - Phytoplankton Functional Type Index Battery | Aquatic Blooms & Pigments | research-model | M1 | Formula specified; not implemented in Atlas |
| 85 | [TSEAI](#tseai) - Methane Inventory Residual Research Model | Atmospheric Methane & Carbon | research-model | M1 | Transport inversion required |
| 86 | [ISSAI](#issai) - ICESat-2 + Sentinel-1 Subsidence Attribution Index | Cross-Sensor Decision Models | research-model | M1 | Formula specified; not implemented in Atlas |
| 87 | [GEAWSI](#geawsi) - GRACE-FO + ECOSTRESS Agricultural Water Stress Index | Cross-Sensor Decision Models | research-model | M1 | Formula specified; not implemented in Atlas |
| 88 | [EMSMMI](#emsmmi) - EMIT Mineral + Sentinel-1 Soil Moisture Index | Cross-Sensor Decision Models | research-model | M1 | Formula specified; not implemented in Atlas |
| 89 | [NFCAI](#nfcai) - NISAR-Optical Biomass Calibration Model | Forest Disturbance & Carbon | research-model | M1 | Field calibration required |
| 90 | [SNUVQI](#snuvqi) - NO₂ + Sentinel-2 Urban Vegetation Air Quality Index | Cross-Sensor Decision Models | research-model | M1 | Formula specified; not implemented in Atlas |
| 91 | [PUENPI](#puenpi) - Coastal Wetland Carbon-Budget Research Model | Cross-Sensor Decision Models | research-model | M1 | Carbon-budget model required |

## Fire Effects & Recovery

- **Family ID:** `fire-effects`
- **Records:** 4 (1 primary; 3 research-model)

<a id="bh-dfsi"></a>
### BH-DFSI - Burned Hillside Surface Context Score

- **Domain:** Wildfire & Post-Fire (`wildfire`)
- **Capability role:** primary in Fire Effects & Recovery
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2 L2A
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Calibrated debris-flow model f(ΔNBR, slope, flow accumulation, soil, rainfall intensity and duration)
```

**Implemented or retained legacy formula**

```text
min(1, 12 × max(0, 0.15 − NBR) × max(0, BSI + 0.1) × max(0, 0.35 − NDVI)); NBR = (B08−B12)/(B08+B12+0.001), NDVI = (B08−B04)/(B08+B04+0.001), BSI = [(B11+B04)−(B08+B02)]/[(B11+B04)+(B08+B02)+0.001]. Evaluated only where dataMask is nonzero, CLM is 0, and SCL is 4, 5, or 6.
```

- **Temporal operator:** Single-scene live proxy; proposed model requires pre/post fire and rainfall windows
- **Spatial operator:** Per-pixel live proxy; proposed model requires terrain and flow-network context
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The live layer combines low NBR, exposed-soil context, and low vegetation cover in one Sentinel-2 scene. It does not compute slope, rainfall, soil moisture, drainage, or debris-flow susceptibility.

**Intended use and inference limit.** Post-fire surface-context screening. Debris-flow or evacuation decisions require terrain, rainfall, soils, inventories, and held-out watershed evaluation.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [USGS Montecito debris-flow release (2018)](https://www.usgs.gov/data/debris-flow-inundation-and-damage-data-9-january-2018-montecito-debris-flow-event)

---

<a id="pshri"></a>
### PSHRI - Post-Fire Soil Hydrophobicity Risk Index

- **Domain:** Wildfire & Post-Fire (`wildfire`)
- **Capability role:** research-model in Fire Effects & Recovery
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** S2+ERA5
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
NDWI_post_rain − NDWI_pre_rain (in ERA5-confirmed precipitation window)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Hydrophobic burned soil resists infiltration, so its optical wetness response after rainfall may be weaker than that of comparably wettable soil. The proposed feature compares NDWI before and after rainfall in an ERA5-confirmed precipitation window. A reflectance change does not measure infiltration or predict runoff or debris flows.

**Intended use and inference limit.** Test whether the wetness response adds information about soil water repellency alongside field observations.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="bsmti"></a>
### BSMTI - Burn Severity Mineralogy Transition Index

- **Domain:** Wildfire & Post-Fire (`wildfire`)
- **Capability role:** research-model in Fire Effects & Recovery
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** EMIT
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
depth(535nm) / depth(486nm)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Fire heating can change iron-oxide phases and visible absorption, including transformation of goethite to hematite under suitable conditions. The proposed feature compares continuum-relative absorption depths near 535 and 486 nanometres. The ratio does not establish mineral transformation sequence, fire temperature, or revegetation outcomes.

**Intended use and inference limit.** Compare the ratio with mineral assays and independent burn-temperature observations.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="ubcdi"></a>
### UBCDI - Understory vs. Canopy Burn Discrimination Index

- **Domain:** Tropical Forest (`tropicalforest`)
- **Capability role:** research-model in Fire Effects & Recovery
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 context; proof target pending
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
NBR × SWIR2_elevation proxy (single-date)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Canopy damage can reduce NIR reflectance and change SWIR2, while intact foliage can obscure understory burning from an optical sensor. The proposed single-date feature combines NBR, which already includes SWIR2, with a further SWIR2 elevation term. It cannot establish the burned layer, carbon loss, or recovery trajectory.

**Intended use and inference limit.** Compare candidate burn patterns with field observations of canopy and understory effects.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [NASA Fire Information for Resource Management System (FIRMS)](https://firms.modaps.eosdis.nasa.gov/)

---


## Fuel Moisture Context

- **Family ID:** `fuel-moisture`
- **Records:** 2 (1 retired; 1 primary)

<a id="sf-eii"></a>
### SF-EII - Canopy Moisture Deficit Calibration Specification

- **Domain:** Wildfire & Post-Fire (`wildfire`)
- **Capability role:** retired in Fuel Moisture Context
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Rebuild required
- **Required inputs:** Sentinel-2 L2A | seasonal reference distribution | field LFMC for stronger inference
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
FuelMask × clip[(NDMI_reference − NDMI_t) / scale_reference, 0, 1]
```

**Implemented or retained legacy formula**

```text
Legacy [(B8A−B11)/(B8A+B11)] × [1−(B08/B12)] retained in source history only
```

- **Temporal operator:** Seasonal anomaly
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The prior multiplicative expression has an unstable physical direction because 1−B08/B12 is commonly negative over vegetation. A seasonal NDMI deficit is the defensible starting feature; LFMC requires field calibration.

**Intended use and inference limit.** Defines a canopy-moisture calibration experiment rather than a pre-ignition hazard product.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [US Drought Monitor — California drought context](https://droughtmonitor.unl.edu/)

---

<a id="lfmpi"></a>
### LFMPI - Live Fuel Moisture Deficit Proxy

- **Domain:** Wildfire & Post-Fire (`wildfire`)
- **Capability role:** primary in Fuel Moisture Context
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Field-calibrated LFMC = f(Sentinel-2 moisture features, vegetation type, season)
```

**Implemented or retained legacy formula**

```text
FuelGate × WaterReject × (1 − NDMI) / 2
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Dimensionless moisture-deficit proxy
- **Calibration:** Uncalibrated

**Physical rationale.** The live layer displays a normalized NDMI deficit over live vegetation after water rejection. It is not calibrated in percent LFMC.

**Intended use and inference limit.** Canopy-moisture context for selecting field-calibration targets.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [Drought.gov California-Nevada October 2021 drought update](https://www.drought.gov/drought-status-updates/drought-status-update-california-nevada-2021-10-15)

---


## Smoke & Extreme Fire Behavior

- **Family ID:** `fire-atmosphere`
- **Records:** 2 (1 reference; 1 research-model)

<a id="saci"></a>
### SACI - UV Absorbing Aerosol Context

- **Domain:** Wildfire & Post-Fire (`wildfire`)
- **Capability role:** reference in Smoke & Extreme Fire Behavior
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** TROPOMI
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Aerosol-composition classifier f(UVAI, AOD, absorption AOD, Ångström exponent, plume height, meteorology)
```

**Implemented or retained legacy formula**

```text
clip(AER_AI_340_380 / 3.5, 0, 1)
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Scaled native UV aerosol-index value
- **Calibration:** Uncalibrated

**Physical rationale.** The live layer displays the TROPOMI 340/380 nm UV Absorbing Aerosol Index. Smoke and desert dust both raise it. It does not calculate AOD340/AOD550 or distinguish smoldering from flaming combustion.

**Intended use and inference limit.** Documents absorbing-aerosol plume context; composition and fire-type inference require additional aerosol products and labels.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [NOAA GML long-range smoke from Bootleg and Dixie fires](https://gml.noaa.gov/aero/net/bld/2021_fires.html)

---

<a id="pcsii"></a>
### PCSII - Thermal–Aerosol Pyroconvection Context

**Former v3 name:** Pyroconvection Detection Index

- **Domain:** Wildfire & Post-Fire (`wildfire`)
- **Capability role:** research-model in Smoke & Extreme Fire Behavior
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** GOES ABI daytime infrared brightness temperatures | Independent collocated aerosol optical-depth retrieval
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
I[BT_3.7–3.9µm − BT_11µm > 0] × I[collocated independent AOD > 1.0]
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Small ice particles in smoke-fed daytime convection can alter shortwave-to-longwave infrared brightness-temperature differences near active fires. The proposed rule combines a positive GOES infrared contrast with a threshold from a separately retrieved aerosol optical-depth product. The coincidence does not uniquely identify pyroconvection or establish warning lead time.

**Intended use and inference limit.** Review candidate pyroconvection scenes with independent cloud-height or radar observations.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---


## Aquatic Blooms & Pigments

- **Family ID:** `aquatic-blooms`
- **Records:** 6 (1 primary; 1 variant; 1 component; 3 research-model)

<a id="peti"></a>
### PETI - Phytoplankton Bloom Context Proxy

- **Domain:** Water Quality & Freshwater (`waterquality`)
- **Capability role:** primary in Aquatic Blooms & Pigments
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Field-calibrated bloom model with temporal persistence and toxin assays
```

**Implemented or retained legacy formula**

```text
WaterGate × max[0, NDCI × RedEdgeContrast × 8]
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The live formula combines red/red-edge contrasts over water. Sentinel-2 has no 620 nm phycocyanin band, and this output does not establish cyanobacterial toxicity.

**Intended use and inference limit.** Bloom-context screening for field sampling, not toxin or drinking-water safety determination.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [NOAA NCCOS Lake Erie HAB 2019 retrospective](https://coastalscience.noaa.gov/news/lake-erie-hab-2019-retrospective-bloom-severity-was-7-3-as-predicted-by-the-seasonal-forecast/)

---

<a id="csrc"></a>
### CSRC - Surface Scum Context Composite

- **Domain:** Water Quality & Freshwater (`waterquality`)
- **Capability role:** variant in Aquatic Blooms & Pigments
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Temporal surface-scum model with repeated clear observations and toxin assays
```

**Implemented or retained legacy formula**

```text
min(1, 3 × I[B03>B11] × max(0, NDCI + 3 × max(0, B08−0.15)) × (1−min(1, max(0, 5 × T)))); NDCI = (B05−B04)/(B05+B04+0.001), T = (B04−B03)/(B04+B03+0.001). Evaluated only where dataMask is nonzero, CLM is 0, and SCL is 4, 5, or 6.
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The live formula combines a red-edge bloom feature, elevated NIR, and a turbidity rejection term. It does not calculate persistence or cyanotoxin risk.

**Intended use and inference limit.** Locates surface-scum-like optical conditions for review and sampling.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [NASA Earthdata: Cleaner Water from Space (Lake Taihu HAB monitoring)](https://www.earthdata.nasa.gov/news/feature-articles/cleaner-water-from-space)

---

<a id="ctpsti"></a>
### CTPSTI - Phytoplankton Pigment Contrast Feature

- **Domain:** Water Quality & Freshwater (`waterquality`)
- **Capability role:** component in Aquatic Blooms & Pigments
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** PACE / DESIS
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
[ρ(560nm) − ρ(620nm)] / [ρ(560nm) + ρ(620nm)]
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The contrast may respond to pigment composition after aquatic atmospheric correction. It cannot determine species, toxin genes, or toxin concentration.

**Intended use and inference limit.** Candidate pigment-balance feature for studies with taxonomy and toxin assays.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="habsdi"></a>
### HABSDI - HAB Species-Level Discrimination Index

- **Domain:** Marine & Coastal (`marine`)
- **Capability role:** research-model in Aquatic Blooms & Pigments
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** PACE / DESIS
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
PC_index − FX_index (cyano) | FX_index − PC_index (diatom)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Phycocyanin-bearing cyanobacteria and fucoxanthin-bearing phytoplankton can contribute different absorption features to a mixed water spectrum. The proposed feature compares phycocyanin and fucoxanthin optical contrasts. Overlapping pigment signatures do not identify species or establish toxicity.

**Intended use and inference limit.** Test the contrasts with field taxonomy, pigment observations, and toxin assays.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="dpcci"></a>
### DPCCI - DESIS Phycocyanin Column Concentration Index

- **Domain:** Hyperspectral-Enabled (`hyperspectral`)
- **Capability role:** research-model in Aquatic Blooms & Pigments
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** DESIS + PACE
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
depth(621nm) / continuum from DESIS 2.55 nm resolution
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Phycocyanin can contribute an absorption feature near 621 nanometres in water spectra. The proposed DESIS feature computes a continuum-relative absorption depth near that wavelength. Other water constituents and retrieval errors can affect the band depth, which does not directly establish pigment concentration or water safety.

**Intended use and inference limit.** Test its relationship to field-measured phycocyanin across water types.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="pftib"></a>
### PFTIB - Phytoplankton Functional Type Index Battery

- **Domain:** Hyperspectral-Enabled (`hyperspectral`)
- **Capability role:** research-model in Aquatic Blooms & Pigments
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** PACE OCI
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
PFT_diatom=Abs(490)/Abs(440) | PFT_hapto=Abs(453)/Abs(490) | etc.
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Pigment mixtures can alter ocean-colour absorption, including associations of fucoxanthin with diatoms, 19′-hexanoyloxyfucoxanthin with some haptophytes, and divinyl chlorophyll with Prochlorococcus. The proposed PACE OCI feature set compares absorption ratios at selected wavelengths. Pigment overlap and mixtures limit taxonomic inference and do not establish community composition, carbon export, or harmful-bloom species.

**Intended use and inference limit.** Evaluate candidate features against taxonomy and calibrated pigment measurements.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---


## Water Condition & Plumes

- **Family ID:** `water-condition-plumes`
- **Records:** 10 (8 research-model; 1 primary; 1 variant)

<a id="swri"></a>
### SWRI - Sewage-Water Release Index

- **Domain:** Water Quality & Freshwater (`waterquality`)
- **Capability role:** research-model in Water Condition & Plumes
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 context; proof target pending
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
turbidity_shock × organic_bloom_proxy × persistence
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Wastewater can increase suspended solids and alter water colour, and nutrient loading can support subsequent pigment changes. The proposed workflow combines a turbidity jump, a bloom-related contrast, and persistence. The optical response cannot identify sewage or establish warning lead time.

**Intended use and inference limit.** Use water sampling and discharge logs to test whether the feature adds information about releases.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [NOAA Florida HAB Event Tracker (2018)](https://www.climate.gov/news-features/event-tracker/harmful-algal-blooms-linger-parts-southern-florida-july-and-august-2018)

---

<a id="dwci"></a>
### DWCI - Drinking Water Catchment Injury Index

- **Domain:** Water Quality & Freshwater (`waterquality`)
- **Capability role:** research-model in Water Condition & Plumes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 context; proof target pending
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
turbidity_anomaly × upstream_flow_weight × persistence
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Upstream suspended sediment may be transported toward an intake along hydraulically connected reaches. The proposed workflow weights persistent optical turbidity anomalies by an upstream-flow factor. It does not model plume arrival time or determine intake safety or treatment costs.

**Intended use and inference limit.** Compare flagged areas with flow observations and intake sampling.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [California Water Boards Camp Fire Report (2018)](https://www.waterboards.ca.gov/drinking_water/certlic/drinkingwater/CampFire.html)

---

<a id="epdi"></a>
### EPDI - Bare-Surface and Water-Turbidity Context

- **Domain:** Water Quality & Freshwater (`waterquality`)
- **Capability role:** primary in Water Condition & Plumes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
ΔBSI_upslope × TurbidityAnomaly_downstream × Persistence with flow-network linkage
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script adds same-pixel bare-surface and water-turbidity features. It does not compute upslope/downstream linkage, change, or persistence.

**Intended use and inference limit.** Compare the retained bare-surface and turbidity feature with mapped sediment plumes and clear-water controls before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [California DWR Pajaro River levee break response (2023)](https://water.ca.gov/News/Blog/2023/Mar-23/DWR-Supports-Flood-Fight-Efforts-at-Pajaro-River-Levee-Break)

---

<a id="rdoci"></a>
### RDOCI - CDOM Spectral-Slope Research Specification

- **Domain:** Water Quality & Freshwater (`waterquality`)
- **Capability role:** research-model in Water Condition & Plumes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Retrieval workflow required
- **Required inputs:** PACE OCI water-leaving reflectance | atmospheric correction | in-water absorption | field DOC/CDOM
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
DOC_estimate = f[aCDOM, spectral slope, optical water type] calibrated to field DOC
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Spectral slope: inverse wavelength; DOC units depend on calibration
- **Calibration:** Uncalibrated

**Physical rationale.** CDOM spectral slope is defined from absorption after atmospheric and aquatic retrieval, not directly from raw 320/412 nm reflectance. DOC inference requires field calibration and water-type controls.

**Intended use and inference limit.** Specifies the measurements needed to test a PACE-enabled DOC/CDOM relationship.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="dtpsi"></a>
### DTPSI - Dam Thermal Plume Stratification Index

- **Domain:** Water Quality & Freshwater (`waterquality`)
- **Capability role:** research-model in Water Condition & Plumes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** Landsat TIRS
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
(LST_downstream_1km − LST_reservoir) / (LST_upstream − LST_reservoir)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Reservoir releases can change downstream surface temperature relative to upstream conditions because reservoir layers can differ thermally. The proposed feature divides the downstream-minus-reservoir surface-temperature contrast by the upstream-minus-reservoir contrast. It cannot identify release depth, dissolved oxygen, or fish habitat from surface temperature.

**Intended use and inference limit.** Compare the relative surface-temperature contrast with release records and water-column profiles.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="gmcpi"></a>
### GMCPI - Glacial Meltwater Chemistry Proxy Index

- **Domain:** Water Quality & Freshwater (`waterquality`)
- **Capability role:** research-model in Water Condition & Plumes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 + PACE
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
CDOM ratio × turbidity proxy in glacier outflow plumes
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Glacier outflows can carry light-scattering mineral flour and differ in dissolved organic matter relative to downstream water. The proposed feature multiplies a turbidity proxy and an optical CDOM ratio in glacier-outflow plumes. These signals can overlap and cannot establish dissolved chemistry or meltwater fraction without independent tracers.

**Intended use and inference limit.** Test the contrast with water samples and independent meltwater tracers.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [USGS / NPS Glacier Monitoring Program](https://www.nps.gov/kefj/index.htm)

---

<a id="sgdci"></a>
### SGDCI - Submarine Groundwater Discharge Chemistry Index

- **Domain:** Marine & Coastal (`marine`)
- **Capability role:** research-model in Water Condition & Plumes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** PACE + ECOSTRESS
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
(ρ_412 / ρ_550) − CDOM_regional_mean within thermal anomaly mask
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Groundwater discharge can change local temperature and dissolved-colour absorption where groundwater differs from receiving water. The proposed feature compares a 412-to-550-nanometre violet-to-green reflectance ratio against regional dissolved-colour context inside a thermal anomaly mask. The surface signal cannot uniquely establish a seep, freshwater origin, or nutrient flux.

**Intended use and inference limit.** Compare the spectral and thermal anomalies with seep tracers and field chemistry.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="cd-uai"></a>
### CD-UAI - Coastal Water Turbidity Context

- **Domain:** Marine & Coastal (`marine`)
- **Capability role:** variant in Water Condition & Plumes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Turbidity anomaly with cloud mask, plume morphology, source context, and multi-date persistence
```

**Implemented or retained legacy formula**

```text
max(0, RedGreenContrast + 0.05) × WaterGate × 6
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Suspended particles can change the visible spectral slope and increase the red-to-green contrast of some coastal waters. The live layer displays a red/green contrast behind a water heuristic and the common SCL/CLM clear-pixel mask. The optical signal does not identify sediment type or establish dredging as its source.

**Intended use and inference limit.** Review coastal water-colour context with independent sediment observations and temporal evidence.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [NASA Earth Observatory: Growing Deltas in Atchafalaya Bay](https://science.nasa.gov/earth/earth-observatory/world-of-change/wax-lake/)

---

<a id="trsi"></a>
### TRSI - Tailings River Shock Index

- **Domain:** Mining & Industrial (`mining`)
- **Capability role:** research-model in Water Condition & Plumes
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 context; proof target pending
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
turbidity_jump × ferric_color_shift × mine_proximity × persistence
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: An iron-bearing tailings release can produce a reddish suspended-sediment plume, although naturally mobilised sediment may look similar. The proposed workflow combines a turbidity change, ferric-colour contrast, mine proximity, and persistence. It does not identify a mine release or establish an operational response time.

**Intended use and inference limit.** Use the feature to select river scenes for comparison with samples and release logs.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [UNEP Samarco disaster profile (2015)](https://www.unep.org/news-and-stories/story/brazil-mine-disaster)

---

<a id="ierpi"></a>
### IERPI - Industrial Effluent River Plume Index

- **Domain:** Mining & Industrial (`mining`)
- **Capability role:** research-model in Water Condition & Plumes
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Landsat-family/Sentinel-2 context
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
turbidity × iron_color_shift × channel_mask
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: A discharge may change suspended material and visible colour within a river channel. The proposed feature combines turbidity and an iron-related colour contrast inside a channel mask. The feature cannot identify an industrial discharge, its chemical composition, or legal status.

**Intended use and inference limit.** Review optical anomalies against upstream controls and discharge sampling.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [EPA Gold King Mine Response Action](https://www.epa.gov/goldkingmine)

---


## Riparian & Floodplain Condition

- **Family ID:** `riparian-flood`
- **Records:** 3 (2 variant; 1 primary)

<a id="rrfi"></a>
### RRFI - Riparian Dry-Bare Context Composite

- **Domain:** Water Quality & Freshwater (`waterquality`)
- **Capability role:** variant in Riparian & Floodplain Condition
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
ΔNDVI_riparian × ΔNDWI_channel × ΔBSI_bank with mapped riparian and channel zones
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script is a single-scene dry, sparsely vegetated, bare-surface feature. It does not measure riparian loss or channel decline without a baseline and spatial masks.

**Intended use and inference limit.** Compare the retained dry, bare-surface feature inside a mapped river corridor with upland controls before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [USGS Upper Rio Grande streamflow and climate response study](https://pubs.usgs.gov/publication/sir20215138)

---

<a id="fcli"></a>
### FCLI - Floodplain SWIR-Vegetation Context

- **Domain:** Water Quality & Freshwater (`waterquality`)
- **Capability role:** primary in Riparian & Floodplain Condition
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
SWIR2 anomaly after inundation × next-season vegetation suppression
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script is a single-scene SWIR2 and low-vegetation feature. It does not compute an anomaly, flood history, contamination, or next-season response.

**Intended use and inference limit.** Compare the retained SWIR2 and low-vegetation feature with mapped flood sediment and paved-surface controls before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [EPA Harvey Response / USGS Sediment Studies](https://www.epa.gov/archive/epa/newsreleases/status-water-systems-areas-affected-harvey.html)

---

<a id="wda-csi"></a>
### WDA-CSI - Wetland-Agriculture Edge Context

- **Domain:** Agriculture & Food (`agriculture`)
- **Capability role:** variant in Riparian & Floodplain Condition
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Multi-date crop-green anomaly × wetland drainage change × mapped peat disturbance
```

**Implemented or retained legacy formula**

```text
max(0, NDCI) × max(0, −NDWI) × OrganicSurfaceHeuristic × 10
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The live formula is a single-scene optical conjunction. It does not measure drainage, NDWI loss, nitrogen addition, or agricultural intrusion.

**Intended use and inference limit.** Context for reviewing wetland edges before land-cover and hydrologic analysis.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [Everglades Foundation on Everglades Agricultural Area peat subsidence](https://www.evergladesfoundation.org/post/everglades-restoration-water-and-climate-change)

---


## Floating & Surface Material

- **Family ID:** `floating-material`
- **Records:** 4 (1 primary; 3 variant)

<a id="smpdi"></a>
### SMPDI - Floating-Material Spectral Contrast

- **Domain:** Marine & Coastal (`marine`)
- **Capability role:** primary in Floating & Surface Material
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 L2A
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Polymer-versus-biomass discrimination using imaging spectroscopy (e.g. EMIT) with labeled floating-material references
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script combines a floating-algae-style baseline residual with NIR/SWIR contrast and water/land gates. The baseline is interpolated B04→B12 rather than the B04→B11 pairing used in common Sentinel-2 FAI implementations, so it is an FAI variant and not the canonical index. Sargassum-versus-plastic discrimination has not been independently evaluated, and the retained script uses no EMIT data.

**Intended use and inference limit.** Compare the retained floating-material feature with labelled floating mats, open-water, and shallow-water controls and with established FDI baselines (Biermann et al., 2020) before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [USF Sargassum Watch System Caribbean bulletins](https://optics.marine.usf.edu/projects/saws.html)

---

<a id="kcdsi"></a>
### KCDSI - Floating or Shallow-Water Vegetation Context

- **Domain:** Marine & Coastal (`marine`)
- **Capability role:** variant in Floating & Surface Material
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2 + S3
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Depth-corrected multi-date kelp-canopy condition model
```

**Implemented or retained legacy formula**

```text
V = max(0, (B08−B04)/(B08+B04+0.001)) × I[B11<0.04 and B03<0.16]. V<0.04 is transparent. Otherwise the ramp receives min(1, 3 × V). Evaluated only where dataMask is nonzero, CLM is 0, and SCL is 4, 5, or 6.
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The live layer displays positive NDVI under a simple low-SWIR water-context gate. It does not correct bathymetry or measure kelp stress.

**Intended use and inference limit.** Candidate floating/shallow vegetation context for labeled kelp mapping.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [Monterey Bay National Marine Sanctuary Kelp Studies](https://montereybay.noaa.gov/)

---

<a id="owsi"></a>
### OWSI - Oil-Related Surface Contrast Proxy

- **Domain:** Marine & Coastal (`marine`)
- **Capability role:** variant in Floating & Surface Material
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 L2A
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Weathering-stage classification from imaging spectroscopy (e.g. EMIT) with sampled oil-age references
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script highlights elevated SWIR1:SWIR2 contrast over water using fixed reflectance gates. Both SWIR bands must clear a signal floor and high near-infrared reflectance is rejected as a precaution against strong glint. Sediment, residual glint, and processing seams can still change the ratio. The contrast cannot establish oil presence, thickness, or age.

**Intended use and inference limit.** Inspect the retained surface-contrast feature alongside true colour and independent incident evidence before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [NOAA Deepwater Horizon oil spill case study](https://response.restoration.noaa.gov/deepwater-horizon-oil-spill-case-study)

---

<a id="mp-pdi"></a>
### MP-PDI - Floating-Debris Candidate Feature

- **Domain:** Marine & Coastal (`marine`)
- **Capability role:** variant in Floating & Surface Material
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Labeled floating-material classifier with explicit natural-debris, foam, Sargassum, cloud, glint, and turbidity controls
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script does not implement explicit foam or Sargassum terms and cannot identify polymer composition from Sentinel-2 alone.

**Intended use and inference limit.** Compare the retained floating-debris feature against labelled floating material and clean-water controls before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [UNEP X-Press Pearl maritime disaster report](https://www.unep.org/resources/report/x-press-pearl-maritime-disaster-sri-lanka-report-un-environmental-advisory-mission)

---


## Coastal Habitat Condition

- **Family ID:** `coastal-habitats`
- **Records:** 3 (1 primary; 2 research-model)

<a id="cbsdi"></a>
### CBSDI - Coral Brightness Context Proxy

- **Domain:** Marine & Coastal (`marine`)
- **Capability role:** primary in Coastal Habitat Condition
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 + PRISMA
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Multi-date, depth-corrected benthic change model with field coral-condition labels
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script implements one brightness/green-red condition only. It does not implement the advertised three stages or determine bleaching, mortality, or algal colonization.

**Intended use and inference limit.** Compare the retained brightness gate with mapped reef and open-water controls before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [Mongabay report on the 2020 Great Barrier Reef bleaching event](https://news.mongabay.com/2020/04/great-barrier-reef-suffers-biggest-bleaching-event-yet/)

---

<a id="mdspi"></a>
### MDSPI - Mangrove Dieback Spatial Pattern Index

- **Domain:** Marine & Coastal (`marine`)
- **Capability role:** research-model in Coastal Habitat Condition
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 + S1; proof target pending
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
NDVI_loss in mangrove zone × BSI_increase
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Mangrove canopy damage can reduce vegetation reflectance and expose substrate, changing the spatial pattern of greenness and bare-soil contrast. The proposed feature pairs NDVI loss with increased BSI inside a mangrove mask. It cannot separate dieback from seasonal leaf changes, tides, or storm disturbance.

**Intended use and inference limit.** Review repeat scenes for possible canopy disturbance, then check seasonal and field observations.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [Sundarbans Forestry Department / UNESCO](https://whc.unesco.org/en/list/798/)

---

<a id="spei"></a>
### SPEI - Seagrass Photosynthetic Efficiency Index

- **Domain:** Marine & Coastal (`marine`)
- **Capability role:** research-model in Coastal Habitat Condition
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Atmospherically corrected visible-band reflectance | Shallow-water bathymetry or a validated depth proxy | Reference benthic cover
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Adapt a visible-band depth-invariant contrast within a clear-water bathymetry window, then calibrate benthic vegetation cover against reference mapping
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Seagrass and other bottom cover can influence visible reflectance in clear shallow water, with the water column changing the observed contrast as depth increases. The revised proposed workflow uses a visible-band depth-invariant contrast in a clear-water bathymetry window. A visible-band benthic contrast is a better research starting point and cannot establish photosynthetic efficiency or carbon sequestration.

**Intended use and inference limit.** Test where the adjusted signal corresponds to mapped seagrass cover.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [Lyzenga (1978) / Adriatic Seagrass Monitoring](https://doi.org/10.1016/0034-4257(78)90029-7)

---


## Crop & Soil Stress

- **Family ID:** `crop-stress`
- **Records:** 4 (1 primary; 2 research-model; 1 variant)

<a id="npdefi"></a>
### NPDefI - Red-Edge and SWIR Crop Contrast Proxy

- **Domain:** Agriculture & Food (`agriculture`)
- **Capability role:** primary in Crop & Soil Stress
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2 L2A
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Nitrogen-versus-phosphorus discrimination calibrated to measured tissue nutrient concentrations, with crop, cultivar, phenology, and soil-background strata
```

**Implemented or retained legacy formula**

```text
I[NDVI>0.2] × clip({[(B04−B05)/(B04+B05)] − [(B12−B11)/(B12+B11)]} + 0.5, 0, 1)
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The live layer differences a red/red-edge contrast against a SWIR2/SWIR1 contrast over vegetated pixels. The red-edge term responds to chlorophyll status, but the SWIR term tracks canopy water and dry-matter (cellulose/lignin) absorption — it is not an anthocyanin signal, because anthocyanins absorb near 500–550 nm and have no SWIR2 feature. The separation of nitrogen from phosphorus limitation is therefore hypothesized, not demonstrated, and the live layer uses no EnMAP data.

**Intended use and inference limit.** Candidate crop-stress contrast for experiments with measured nutrient data; it does not identify which nutrient is limiting.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [Iowa State nutrient deficiencies guide](https://www.agronext.iastate.edu/soilfertility/nutrientdeficiencies.html)

---

<a id="scspi"></a>
### SCSPI - Soil Compaction Spectral Proxy Index

- **Domain:** Agriculture & Food (`agriculture`)
- **Capability role:** research-model in Crop & Soil Stress
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 context; proof target pending
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
[1−(B11/B12)] × (B03/B02)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Compaction can alter near-surface porosity, crust texture, and moisture, which may change bare-soil reflectance. The proposed feature combines a SWIR contrast with a green-to-blue reflectance ratio during bare-field conditions. The ratios do not isolate compaction from mineralogy or moisture or establish a subsoiling benefit.

**Intended use and inference limit.** Compare the feature with controlled moisture conditions and measured bulk density or penetration resistance.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [Kansas State Agricultural Extension Soil Studies](https://www.ksre.k-state.edu/)

---

<a id="apri"></a>
### APRI - Crop Heat and Wetness Stress Specification

**Former v3 name:** Aflatoxin Pre-Harvest Risk Index

- **Domain:** Agriculture & Food (`agriculture`)
- **Capability role:** research-model in Crop & Soil Stress
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** ECOSTRESS + S2 + ERA5
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
(LST_anomaly/σ) × [1−NDWI] × heat_accumulation_days
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Heat and moisture stress during flowering and grain fill may create conditions favourable to Aspergillus infection and aflatoxin accumulation in susceptible crops. The proposed feature multiplies a standardised surface-temperature anomaly, an optical wetness deficit, and accumulated heat days. This non-live method cannot establish contamination, health outcomes, or cases prevented.

**Intended use and inference limit.** Evaluate the feature against crop-stage records and measured aflatoxin concentrations.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="pdsdi"></a>
### PDSDI - Crop Red-Edge and Dryness Context

- **Domain:** Agriculture & Food (`agriculture`)
- **Capability role:** variant in Crop & Soil Stress
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Spatial NDVI texture normalized by crop, phenology, moisture, and management baselines
```

**Implemented or retained legacy formula**

```text
max(0, 0.6−NDRE) × max(0, B11/B08−0.5) × 4
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The live layer contains no texture or spatial variance and cannot distinguish pesticide stress from drought, disease, nutrient limitation, or management.

**Intended use and inference limit.** Crop stress context for a labeled causal-discrimination study.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [University of Illinois Crop Sciences Research](https://cropsciences.illinois.edu/)

---


## Agricultural Management

- **Family ID:** `agri-management`
- **Records:** 2 (1 primary; 1 research-model)

<a id="cctti"></a>
### CCTTI - Single-Scene Cover Greenness and Bare-Soil Contrast

**Former v3 name:** Cover Crop Termination Timing Index

- **Domain:** Agriculture & Food (`agriculture`)
- **Capability role:** primary in Agricultural Management
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2 time series
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
NDVI_cover_green × (1−soil_tillage_signal)
```

**Implemented or retained legacy formula**

```text
min(1, 4 × max(0, NDVI−0.25) × [1−max(0, BSI)]); NDVI = (B08−B04)/(B08+B04+0.001), BSI = [(B11+B04)−(B08+B02)]/[(B11+B04)+(B08+B02)+0.001]. Evaluated only where dataMask is nonzero, CLM is 0, and SCL is 4, 5, or 6.
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Cover crops can lose green biomass after termination, and some termination treatments expose soil that changes bare-soil contrast. The live single-scene score multiplies NDVI above a threshold by a bare-soil penalty before applying a display gain. One scene cannot identify termination timing or estimate nitrogen credit.

**Intended use and inference limit.** Review single-scene cover greenness alongside separately collected crop and field history.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [Illinois Department of Agriculture I-COVER program](https://agr.illinois.gov/resources/landwater/i-cover.html)

---

<a id="iwuei"></a>
### IWUEI - Irrigation Water Use Efficiency Index

- **Domain:** Agriculture & Food (`agriculture`)
- **Capability role:** research-model in Agricultural Management
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** ECOSTRESS + S1
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
ET_ecostress / (precipitation_ERA5 + irrigation_proxy_S1)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Irrigation can sustain evapotranspiration above local rainfall, and a radar backscatter change can indicate recent wetting under suitable field conditions. The proposed feature divides evapotranspiration by precipitation plus a radar-derived irrigation proxy. Radar wetting and precipitation do not establish applied irrigation volume or field water-use efficiency.

**Intended use and inference limit.** Test the ratio with metered deliveries and field water balances.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---


## Mining Surfaces & Risk

- **Family ID:** `mining-risk`
- **Records:** 6 (1 primary; 1 retired; 4 research-model)

<a id="tdr-asi"></a>
### TDR-ASI - Mining Iron-SWIR Context Proxy

- **Domain:** Mining & Industrial (`mining`)
- **Capability role:** primary in Mining Surfaces & Risk
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Field-informed mineral/turbidity anomaly with mine, channel, and time-series context
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script contains no mine-proximity term and cannot uniquely identify jarosite, sulfate, or a tailings release from Sentinel-2 ratios.

**Intended use and inference limit.** Compare the retained iron and SWIR contrast with mapped tailings and dry-soil controls before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [NASA Earth Observatory: Mining Peru's Cerro de Pasco](https://science.nasa.gov/earth/earth-observatory/mining-perus-cerro-de-pasco-144481/)

---

<a id="amdphi"></a>
### AMDPHI - AMD Iron-Mineral Calibration Specification

- **Domain:** Mining & Industrial (`mining`)
- **Capability role:** retired in Mining Surfaces & Risk
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Rebuild required
- **Required inputs:** surface reflectance | field pH | XRD/mineralogy | spectral library | held-out sites
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
pH_estimate = f(mineral features, field pH, water/soil context) with held-out sites
```

**Implemented or retained legacy formula**

```text
Legacy visible ratio-of-ratios retired from live display because its denominator is unstable near zero
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Iron-mineral assemblages can be associated with acidity, but the prior ratio was numerically unstable and not a direct pH measurement.

**Intended use and inference limit.** Defines a mineral and field-chemistry calibration study; no current pH retrieval is claimed.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [USGS Iron Mountain environmental effects profile](https://ca.water.usgs.gov/projects/iron_mountain/environment.html)

---

<a id="tdsii"></a>
### TDSII - Tailings Change-Risk Calibration Model

- **Domain:** Mining & Industrial (`mining`)
- **Capability role:** research-model in Mining Surfaces & Risk
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Calibrated model required
- **Required inputs:** S2 + S1 InSAR
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Coefficients fitted to documented incidents and stable control facilities
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Calibrated event probability or declared risk score
- **Calibration:** Uncalibrated

**Physical rationale.** Optical indices and deformation rates have different units and cannot be added with arbitrary weights. Predictors require normalization, temporal alignment, labels, and learned coefficients.

**Intended use and inference limit.** Specifies a prospective multi-sensor risk experiment, not a deployed failure-warning system.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="reesai"></a>
### REESAI - Rare Earth Element Surface Anomaly Index

- **Domain:** Mining & Industrial (`mining`)
- **Capability role:** research-model in Mining Surfaces & Risk
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** EnMAP + EMIT
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
1−ρ(803nm)/[ρ(780nm)+interpolated_continuum]
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Neodymium in suitable mineral assemblages can produce an absorption feature near 803 nanometres through electronic transitions. The proposed reflectance expression uses an additive shoulder-plus-continuum denominator and is a heuristic rather than standard continuum-removed band depth. The contrast does not establish rare-earth grade or uniquely identify a deposit in mineral mixtures.

**Intended use and inference limit.** Test sensitivity with spectral libraries and field samples.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="ccrbi"></a>
### CCRBI - Coal Combustion Residue Bioaccumulation Index

- **Domain:** Mining & Industrial (`mining`)
- **Capability role:** research-model in Mining Surfaces & Risk
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 context; proof target pending
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
[(B04−B08)/(B04+B08)] × [B03/(B11+0.01)]
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Bioavailable arsenic or selenium from coal residues can stress plants and may alter visible pigments and canopy reflectance, as investigated in pot and UAV experiments by Goldstein-Plesser et al. (published online 2025, doi:10.1007/s10661-025-14719-7). The proposed feature multiplies a red-to-NIR contrast by a green-to-SWIR ratio. The spectral response cannot establish element uptake, a buried deposit, or a leachate pathway.

**Intended use and inference limit.** Compare the feature with mapped sites and paired plant, soil, and water samples.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [TVA Kingston Fossil Plant Recovery / EPA Reports](https://www.epa.gov/tn/kingston-coal-ash-spill)

---

<a id="hlpii"></a>
### HLPII - Heap Leach Pad Integrity Index

- **Domain:** Mining & Industrial (`mining`)
- **Capability role:** research-model in Mining Surfaces & Risk
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** S2 + EMIT
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
SWIR2_anomaly in liner failure zone + EMIT mineral alteration downslope
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Leachate can alter minerals along exposed flow paths and thereby change shortwave-infrared reflectance. The proposed method pairs a SWIR2 anomaly with imaging-spectroscopy features of altered minerals downslope. The surface signal cannot establish a liner failure or identify cyanide or acid without field evidence.

**Intended use and inference limit.** Compare candidate anomalies with independent liner inspection and water chemistry.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---


## Urban Surface Condition

- **Family ID:** `urban-surfaces`
- **Records:** 6 (1 primary; 2 component; 3 research-model)

<a id="ec-aci"></a>
### EC-ACI - Urban Canopy-Loss & Dry-Surface Context Index

- **Domain:** Urban & Infrastructure (`urban`)
- **Capability role:** primary in Urban Surface Condition
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2 L2A
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
LST-based heat-island model = f(ECOSTRESS/thermal LST, NDVI, surface moisture, urban morphology, time-of-day)
```

**Implemented or retained legacy formula**

```text
max(0, 0.4 − NDVI) × max(0, MSI − 0.8) × 3
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The live layer combines an NDVI deficit with a SWIR/NIR moisture-stress ratio (MSI = B11/B08) over Sentinel-2 optical bands only. It does not read ECOSTRESS or any thermal data, and the output is not a land-surface-temperature or heat-island-intensity measurement.

**Intended use and inference limit.** Screens neighborhoods for low-canopy, dry-surface context associated with urban heat exposure. Measuring heat-island intensity itself requires thermal/LST data this layer does not use.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [WMO July 2019 hottest-month analysis](https://wmo.int/media/july-matched-and-maybe-broke-record-hottest-month-analysis-began)

---

<a id="hsai"></a>
### HSAI - Low-Vegetation Bare-Surface Context

- **Domain:** Urban & Infrastructure (`urban`)
- **Capability role:** component in Urban Surface Condition
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Tree-canopy and shade-access model inside an explicit urban residential mask
```

**Implemented or retained legacy formula**

```text
max(0, 0.3−NDVI) × max(0, BSI+0.05) × 6
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The live formula contains no urban, residential, tree-crown, or shade mask. It is a generic low-vegetation/bare-surface feature.

**Intended use and inference limit.** Input feature for an urban shade-access model with canopy and population data.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [NASA VEDA Urban Heating dashboard](https://www.earthdata.nasa.gov/dashboard/data-catalog/urban-heating)

---

<a id="spsri"></a>
### SPSRI - Solar Panel Soiling Remote Index

- **Domain:** Urban & Infrastructure (`urban`)
- **Capability role:** research-model in Urban Surface Condition
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 + Planet
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
(ρ_B02 − baseline_B02) / baseline_B02 × (B11/B12)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Dust can brighten otherwise dark photovoltaic surfaces, and some dust minerals may alter shortwave-infrared reflectance. The proposed score weights visible brightening relative to a clean-panel baseline by a SWIR ratio. Mixed pixels and varying panel geometry limit the feature, which cannot determine deposit composition or power losses.

**Intended use and inference limit.** Test the score against panel inspections and measured generation before evaluating cleaning decisions.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [NREL Solar Soiling Mitigation Studies](https://www.nrel.gov/pv/soiling.html)

---

<a id="uciei"></a>
### UCIEI - Urban Cool Infrastructure Effectiveness Index

- **Domain:** Urban & Infrastructure (`urban`)
- **Capability role:** research-model in Urban Surface Condition
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** S2 + ECOSTRESS
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
(1−albedo_satellite) × LST_anomaly
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Higher albedo can reduce absorbed solar energy and vegetation can divert energy to evapotranspiration, so surfaces with similar albedo can differ thermally. The proposed score multiplies one minus satellite albedo by a land-surface-temperature anomaly. It cannot isolate cooling caused by an intervention or estimate evapotranspiration or pedestrian heat exposure.

**Intended use and inference limit.** Compare candidate surfaces under matched weather and land-cover conditions.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="pcadi"></a>
### PCADI - Dark Paved-Surface Context

- **Domain:** Urban & Infrastructure (`urban`)
- **Capability role:** component in Urban Surface Condition
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
RoadMask × (B02_t−B02_baseline)/B02_baseline with material and maintenance controls
```

**Implemented or retained legacy formula**

```text
I[B02,B03,B04<0.15 and NDVI<0.05] × (1−8×mean(B02,B03,B04))
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The live formula has neither a road mask nor a temporal baseline and therefore cannot retrieve pavement age or condition.

**Intended use and inference limit.** Dark, low-vegetation surface context for a road-condition change study.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [City of Phoenix street pavement maintenance and cool pavement program](https://www.phoenix.gov/administration/departments/streets/initiatives/pavement-maintenance/cool-pavement-program.html)

---

<a id="csdei"></a>
### CSDEI - Construction Site Silica Dust Emission Index

- **Domain:** Urban & Infrastructure (`urban`)
- **Capability role:** research-model in Urban Surface Condition
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** Independent aerosol optical-depth retrieval | Construction-site footprints | Wind fields
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
AOD_anomaly × construction_site_proximity × wind_vector
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Under suitable winds, dust emissions can contribute to downwind aerosol enhancements near construction activity. The proposed workflow combines an independently retrieved column aerosol optical-depth anomaly with a construction-site proximity term and a wind vector. The column signal cannot establish silica composition, individual exposure, or regulatory exceedance.

**Intended use and inference limit.** Compare candidate aerosol patterns with site activity logs and ground sampling.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---


## Landfill Surface Context

- **Family ID:** `landfill-context`
- **Records:** 2 (2 component)

<a id="lfgvi"></a>
### LFGVI - Landfill Vegetation-Stress Context

- **Domain:** Urban & Infrastructure (`urban`)
- **Capability role:** component in Landfill Surface Context
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
LandfillMask × temporal vegetation anomaly × spatial-pattern features × field gas measurements
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script contains no annular/ring-pattern operator and vegetation stress is not specific to landfill gas.

**Intended use and inference limit.** Compare the retained vegetation feature over several seasons with similar nearby fields and field gas measurements before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [NYSDEC notice: Seneca Meadows Valley Infill project](https://dec.ny.gov/news/environmental-notice-bulletin/2024-04-10/seqr/towns-of-seneca-falls-and-waterloo-seneca-meadows-inc-valley-infill-project)

---

<a id="lrd-vsi"></a>
### LRD-VSI - Vegetation-Moisture Anomaly Context

- **Domain:** Urban & Infrastructure (`urban`)
- **Capability role:** component in Landfill Surface Context
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
LandfillMask × downslope flow path × temporal vegetation and water anomaly
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script contains no landfill boundary, downslope channel, baseline, or source attribution.

**Intended use and inference limit.** Compare the retained wet, low-vegetation feature with mapped ponds and field-sampled leachate sites before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [NYSDEC notice: Seneca Meadows Valley Infill project](https://dec.ny.gov/news/environmental-notice-bulletin/2024-04-10/seqr/towns-of-seneca-falls-and-waterloo-seneca-meadows-inc-valley-infill-project)

---


## Permafrost & Peat Change

- **Family ID:** `permafrost-change`
- **Records:** 5 (2 component; 1 primary; 2 research-model)

<a id="tt-api"></a>
### TT-API - Wet Exposed-Peat Context

- **Domain:** Permafrost & Arctic (`permafrost`)
- **Capability role:** component in Permafrost & Peat Change
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Multi-date peat exposure × mapped slump-edge displacement × terrain context
```

**Implemented or retained legacy formula**

```text
PeatReflectanceHeuristic × max(0,0.3−NDVI) × max(0,NDWI+0.3) × 8
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The live code contains no edge-collapse or change operator and cannot establish active thermokarst expansion.

**Intended use and inference limit.** Wet exposed-organic-surface context for time-series thermokarst mapping.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [Keskitalo et al. (2021): field-mapped Peel Plateau thaw slumps](https://www.frontiersin.org/journals/earth-science/articles/10.3389/feart.2021.642675/full)

---

<a id="tperi"></a>
### TPERI - Thermokarst Pond-Edge Context

- **Domain:** Permafrost & Arctic (`permafrost`)
- **Capability role:** component in Permafrost & Peat Change
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 bi-temporal
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Expansion rate = [Area(t2)−Area(t1)] / [t2−t1], with boundary-registration uncertainty
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Retained script: dimensionless context; proposed rate: area/time or distance/time
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script is a single-scene wet peat-edge feature. Rate and expansion require registered dates and mapped boundaries.

**Intended use and inference limit.** Compare the retained pond-edge gate with mapped thermokarst pond margins and river-bar controls before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [Natural Resources Canada Mackenzie Valley permafrost monitoring publication](https://ostrnrcan-dostrncan.canada.ca/entities/publication/322833e9-a6fa-41bc-8b67-de66b1b39940)

---

<a id="pcei"></a>
### PCEI - Low-Greenness Dry-Surface Contrast

**Former v3 name:** Peat Carbon Exposure Index

- **Domain:** Permafrost & Arctic (`permafrost`)
- **Capability role:** primary in Permafrost & Peat Change
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M3 - Live catalog visualization
- **Formula status:** Live screening proxy
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
(1−NDVI) × high_SWIR2 × (1−NDWI)
```

**Implemented or retained legacy formula**

```text
min(1, 6 × max(0, 0.5−NDVI) × max(0, −NDWI) × I[B12>0.08]); NDVI = (B08−B04)/(B08+B04+0.001), NDWI = (B03−B08)/(B03+B08+0.001). Evaluated only where dataMask is nonzero, CLM is 0, and SCL is 4, 5, or 6.
```

- **Temporal operator:** Single-scene
- **Spatial operator:** Per-pixel
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Sparse vegetation and differences in moisture and organic composition can change the optical contrast of exposed peat and other surfaces. The live layer multiplies low NDVI by a green-versus-NIR non-water contrast for pixels above a fixed SWIR2 threshold, then applies a display gain. The score does not identify peat exposure or estimate carbon stocks, oxidation, or emissions.

**Intended use and inference limit.** Review dry, low-vegetation surface contrast near mapped peatlands alongside field observations.

**Evidence and validation.** Reviewed event context; not performance evidence. Not independently evaluated (below V1).

**Context source.** [Government of Ireland: Bord na Móna Bog Rehabilitation Scheme](https://www.gov.ie/en/publication/136a7-bord-na-mona-bog-rehabilitation-scheme)

---

<a id="fgdci"></a>
### FGDCI - Frozen Ground Dielectric Change Index

- **Domain:** Permafrost & Arctic (`permafrost`)
- **Capability role:** research-model in Permafrost & Peat Change
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-1 SAR proof target pending
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
(VV_dB − VH_dB) − seasonal_mean(VV_dB − VH_dB)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Freezing can lower the effective soil dielectric response relative to thawed wet soil, changing C-band backscatter under comparable surface conditions. The proposed feature subtracts a seasonal baseline from the VV-minus-VH backscatter contrast. Snow, moisture, roughness, and vegetation can also change the signal, which does not measure active-layer depth.

**Intended use and inference limit.** Evaluate seasonal anomalies against ground freeze/thaw measurements.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [C-band SAR freeze/thaw detection (Sentinel-1) — see ESA S1 user guide](https://sentinels.copernicus.eu/web/sentinel/user-guides/sentinel-1-sar)

---

<a id="alsi"></a>
### ALSI - Active Layer Depth Thermal-Spectral Composite

- **Domain:** Permafrost & Arctic (`permafrost`)
- **Capability role:** research-model in Permafrost & Peat Change
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** ECOSTRESS + Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
0.6×(LST_anomaly/σ) + 0.4×[(B12−B11)/(B12+B11)]
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Surface thermal conditions and frost-related mineral exposure may covary with thaw depth at some sites. The proposed composite adds a surface-temperature anomaly and a SWIR mineral contrast using fixed weights. It cannot establish active-layer thickness without calibration against measured depths.

**Intended use and inference limit.** Test the composite with measured active-layer depths and surface conditions.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---


## Snow Pigment Context

- **Family ID:** `snow-algae`
- **Records:** 1 (1 primary)

<a id="sabsi"></a>
### SABSI - Bright-Snow Red-Green Context

- **Domain:** Permafrost & Arctic (`permafrost`)
- **Capability role:** primary in Snow Pigment Context
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 L2A
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
SnowMask × pigment model calibrated to algae abundance and impurities, with higher-cadence imagery (e.g. Planet) for bloom timing
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script uses visible-band brightness rather than NDSI and cannot uniquely attribute red snow to algae. The absolute brightness gates (B02, B03 > 0.4) assume offset-corrected surface reflectance. The retained script uses no Planet data.

**Intended use and inference limit.** Compare the retained red-green contrast with sampled snow-algae sites and clean-snow controls before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [Greenland Ice Sheet Algae Project / Nature](https://www.nature.com/articles/s41561-020-0582-5)

---


## Wetland Gas Surface Context

- **Family ID:** `wetland-gas`
- **Records:** 2 (2 component)

<a id="mepsi"></a>
### MEPSI - Open Shallow-Water Pond Context

- **Domain:** Permafrost & Arctic (`permafrost`)
- **Capability role:** component in Wetland Gas Surface Context
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 L2A
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Ebullition-pond identification calibrated to measured methane flux, with higher-cadence imagery (e.g. Planet) for pond dynamics
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script gates on open water with low vegetation and low red-edge chlorophyll contrast. The third term is NDCI, a chlorophyll-a water index, used here as a bare-water proxy rather than a macrophyte measurement. On dark tundra lakes red and red-edge reflectance are both near 0.01, so NDCI sits at the 0.05 cutoff and most lakes are rejected. Ebullition is not observed, and the retained script uses no Planet data.

**Intended use and inference limit.** Compare the retained pond gate with mapped surface water and measured pond methane flux before proposing a live proof target; plain NDWI already separates open water from land.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [High carbon emissions from thermokarst lakes of Western Siberia](https://www.nature.com/articles/s41467-019-09592-1)

---

<a id="mhssp"></a>
### MHSSP - Open Anoxic-Surface Context Proxy

- **Domain:** Wetland & Peatland (`wetland`)
- **Capability role:** component in Wetland Gas Surface Context
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 L2A
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Surface-context features combined with an atmospheric methane retrieval (e.g. TROPOMI) and plume-transport modelling
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script identifies wet, low-vegetation, low-red-edge surfaces. The red-edge term is a fixed threshold, not the advertised normalization against a local maximum. It does not measure methane flux or identify emission hotspots, and the retained script uses no TROPOMI data.

**Intended use and inference limit.** Compare the retained surface feature with turbid-water controls and chamber or tower methane measurements before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [NASA DeltaX Project / USGS Wetlands Center](https://deltax.jpl.nasa.gov/)

---


## Forest Canopy Condition

- **Family ID:** `forest-canopy`
- **Records:** 3 (1 primary; 1 variant; 1 research-model)

<a id="pdcsi"></a>
### PDCSI - Canopy Red-Edge Ratio Contrast

**Former v3 name:** Pre-Deforestation Canopy Stress Index

- **Domain:** Tropical Forest (`tropicalforest`)
- **Capability role:** primary in Forest Canopy Condition
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
[(B06−B05)/(B06+B05)] − [(B8A−B08)/(B8A+B08)]
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Canopy thinning and pigment change can alter red-edge reflectance ratios, although similar shifts can arise without future forest loss. The retained script differences two red-edge ratios and then inverts, offsets, and scales the result for display. It does not use a time series and has no validated 6–18 month warning window.

**Intended use and inference limit.** Compare the retained canopy contrast with dated degradation polygons and labelled canopy controls before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [INPE TerraBrasilis PRODES and DETER data platform](https://terrabrasilis.dpi.inpe.br/en/home-page/)

---

<a id="lisi"></a>
### LISI - Canopy NIR/SWIR Structural Contrast

- **Domain:** Tropical Forest (`tropicalforest`)
- **Capability role:** variant in Forest Canopy Condition
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Liana-infestation mapping calibrated to crown-level infestation labels with geographically blocked evaluation
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script scales a NIR/SWIR difference by an EVI-style denominator and a NIR:SWIR1 ratio. The denominator includes a B11 term that earlier documentation omitted, so it is not the EVI denominator despite the similar shape; the expression is an EVI-inspired structural contrast rather than EVI applied to lianas. Liana-versus-tree separation is hypothesized, not demonstrated.

**Intended use and inference limit.** Compare the retained canopy contrast with crown-level liana labels and prior UAV/airborne work (Waite et al., 2019; Chandler et al., 2021) before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [PMC review on remote sensing for liana infestation detection](https://pmc.ncbi.nlm.nih.gov/articles/PMC12035525/)

---

<a id="etcsi"></a>
### ETCSI - Emergent Tree Crown Stress Index

- **Domain:** Tropical Forest (`tropicalforest`)
- **Capability role:** research-model in Forest Canopy Condition
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** Planet + Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Per-crown red-edge stress from Planet 3 m delineation + S2 spectral
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Changes in canopy pigment and structure may alter red-edge reflectance over emergent crowns. The proposed workflow assigns Sentinel-2 red-edge features to crowns delineated from higher-resolution imagery. Mixed pixels and coarse spectral support can include neighbouring crowns and cannot establish individual tree health.

**Intended use and inference limit.** Compare the features with repeated crown-level field observations.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---


## Forest Disturbance & Carbon

- **Family ID:** `forest-disturbance`
- **Records:** 3 (3 research-model)

<a id="fedgi"></a>
### FEDGI - Forest Edge Degradation Gradient Index

- **Domain:** Tropical Forest (`tropicalforest`)
- **Capability role:** research-model in Forest Disturbance & Carbon
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 context; proof target pending
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
NDVI gradient magnitude from interior toward edge
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Edge-associated microclimate and vegetation changes can produce a greenness gradient from forest interior toward a clearing. The proposed workflow measures NDVI gradient magnitude relative to a mapped forest edge. The gradient does not establish ecological degradation, its penetration depth, or effective habitat area.

**Intended use and inference limit.** Compare edge-associated gradients with independent habitat or structure measurements.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [Hansen et al. Global Forest Change](https://glads.umd.edu/dataset/global-forest-change)

---

<a id="slsdi"></a>
### SLSDI - Forest Canopy-Gap Context Specification

**Former v3 name:** Selective Logging Scar Detection Index

- **Domain:** Tropical Forest (`tropicalforest`)
- **Capability role:** research-model in Forest Disturbance & Carbon
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 + Planet
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
BSI_gap × NDVI_gap × canopy_context
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Removal of trees can form small canopy gaps with less vegetation and more exposed soil than nearby intact forest. The proposed feature combines a gap bare-soil contrast, a gap vegetation contrast, and surrounding canopy context. The feature cannot establish logging as the cause of a gap or determine whether it was illegal.

**Intended use and inference limit.** Review candidate canopy gaps alongside disturbance history and independent surveys.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [PNG Forest Authority Concession Audits](http://www.forestry.gov.pg/)

---

<a id="nfcai"></a>
### NFCAI - NISAR-Optical Biomass Calibration Model

- **Domain:** Cross-Sensor Fusion (`crosssensor`)
- **Capability role:** research-model in Forest Disturbance & Carbon
- **Contribution:** C3 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Field calibration required
- **Required inputs:** NISAR L-band products | Sentinel-2 canopy features | topography | biomass plots | allometry
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Carbon = AGB_estimate × carbon_fraction with plot, allometric, saturation, and model uncertainty
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Biomass or carbon per area after calibration
- **Calibration:** Uncalibrated

**Physical rationale.** Radar backscatter and NDVI trend cannot be combined as an uncalibrated carbon equation, and NDVI trend is not a stand-age measurement. NISAR launched in 2025.

**Intended use and inference limit.** Defines a plot-calibrated biomass and carbon experiment using NISAR science data.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---


## Dryland Surface Processes

- **Family ID:** `dryland-processes`
- **Records:** 6 (5 research-model; 1 component)

<a id="bscmci"></a>
### BSCMCI - Biological Soil Crust Multi-Condition Index

- **Domain:** Dryland & Arid (`dryland`)
- **Capability role:** research-model in Dryland Surface Processes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** PRISMA / DESIS
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
[(ρ680−ρ720)/(ρ680+ρ720)] × [(ρ550/ρ670)−1]
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Differences in cyanobacterial, algal, or lichen pigments may change the surface spectrum of biological soil crusts. The proposed feature multiplies a 680-to-720-nanometre contrast by a 550-to-670-nanometre ratio term. A mixed surface spectrum cannot establish crust stage, soil stability, or dust emission.

**Intended use and inference limit.** Test the feature with field labels for soil-crust cover and condition.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="sbci"></a>
### SBCI - Sabkha Brine Chemistry Index

- **Domain:** Dryland & Arid (`dryland`)
- **Capability role:** research-model in Dryland Surface Processes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** EMIT
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
depth(2217nm) / depth(2175nm)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Evaporative concentration and local depositional conditions can change sulfate mineral assemblages, shifting the balance of gypsum and anhydrite features. The proposed feature compares absorption depths near 2217 and 2175 nanometres. The ratio cannot retrieve brine concentration or its history independently of mineralogy and depositional context.

**Intended use and inference limit.** Compare the ratio with mineral assays and site stratigraphy.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="cscai"></a>
### CSCAI - Caliche Surface Carbonate Accumulation Index

- **Domain:** Dryland & Arid (`dryland`)
- **Capability role:** research-model in Dryland Surface Processes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** EnMAP
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
depth(2335nm) / depth(2160nm)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Calcite-bearing surfaces may show carbonate absorption near 2335 nanometres relative to a shorter-wavelength feature. The proposed feature compares the continuum-relative band depths near 2335 and 2160 nanometres. The ratio cannot assign a caliche development stage or establish hydraulic properties.

**Intended use and inference limit.** Test how the ratio changes with laboratory carbonate measurements and field caliche descriptions.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="defpi"></a>
### DEFPI - Dust Emission Flux Proxy Index

- **Domain:** Dryland & Arid (`dryland`)
- **Capability role:** research-model in Dryland Surface Processes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** EMIT + S2 + SMAP
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
mineral_erodibility(EMIT) × BSI(S2) × (1−soil_moisture(SMAP))
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Mineral erodibility can increase available dust while bare surfaces and low moisture leave material more susceptible to wind entrainment. The proposed feature multiplies mineral erodibility, bare-soil contrast, and an inverse soil-moisture term. Without wind and independent emission measurements it does not estimate a dust flux.

**Intended use and inference limit.** Compare candidate dust-source conditions with emission observations before inventory modeling.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="dlpehi"></a>
### DLPEHI - Sparse-Vegetation and Bare-Soil Dryland Context

- **Domain:** Dryland & Arid (`dryland`)
- **Capability role:** component in Dryland Surface Processes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 L2A
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Oviposition-habitat model combining soil moisture, sparse-vegetation cover, and soil texture with a rainfall gate (e.g. GPM) and validated against ground locust survey records
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script gates on a sparse-vegetation NDVI window and an intermediate NDWI window, then scales a standard bare-soil index. The advertised NDTI texture term is NOT implemented — NDTI requires B12, which this script does not load — and a BSI bare-soil contrast stands in for it. The NDVI window is 0.05–0.35 as coded, not the 0.1–0.3 previously advertised, and NDWI acts as a gate rather than a multiplicative factor. There is no rainfall input, so no GPM data is used.

**Intended use and inference limit.** Compare the retained sparse-vegetation and bare-soil gate with surveyed dryland cover classes before proposing a live proof target. Locust habitat or outbreak warning requires rainfall history, soil texture, and ground survey confirmation.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [FAO desert locust crisis response page](https://www.fao.org/emergencies/where-we-work/desert-locust-crisis/)

---

<a id="aibeai"></a>
### AIBEAI - Arroyo Incision and Bank Erosion Activity Index

- **Domain:** Dryland & Arid (`dryland`)
- **Capability role:** research-model in Dryland Surface Processes
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 + Planet
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
BSI_channel_bottom / NDVI_channel_margin
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Incision can expose bright mineral soil, while stable banks may support vegetation that changes the margin spectrum. The proposed feature divides channel-bottom BSI by bank-margin NDVI, making the ratio unstable when margin NDVI approaches zero. One date does not establish incision, erosion rate, or sediment delivery.

**Intended use and inference limit.** Use repeat surveys to test whether the ratio corresponds to channel change.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [USGS Arroyo Restoration / Bureau of Land Management](https://www.blm.gov/new-mexico)

---


## Wetland Hydrology

- **Family ID:** `wetland-hydrology`
- **Records:** 3 (1 research-model; 2 component)

<a id="pwtdi"></a>
### PWTDI - Peatland Water-Table Calibration Model

- **Domain:** Wetland & Peatland (`wetland`)
- **Capability role:** research-model in Wetland Hydrology
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Field calibration required
- **Required inputs:** Sentinel-1 GRD | Sentinel-2 L2A | water-table loggers | vegetation and seasonal covariates
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Logger-calibrated regression with geographic and temporal holdouts
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Estimated depth after calibration
- **Calibration:** Uncalibrated

**Physical rationale.** Sentinel-2 B09 is a coarse atmospheric-water-vapor band, not a direct 970/1020 nm Sphagnum water-content channel. Water-table depth must be calibrated to in-situ loggers.

**Intended use and inference limit.** Defines a radar-optical water-table experiment rather than an operational WTD product.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [Biebrza National Park Research / Copernicus EMS](https://www.biebrza.org.pl/)

---

<a id="tfidi"></a>
### TFIDI - Single-Date Tidal-Zone Wetness Context

- **Domain:** Wetland & Peatland (`wetland`)
- **Capability role:** component in Wetland Hydrology
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Clear-observation NDWI percentile spread across a tidal time series
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script contains no variability calculation. It displays a single-date intermediate wetness condition, and its NDWI window and SWIR gate leave most intermittently flooded ground dark.

**Intended use and inference limit.** Compare a hydroperiod time series with mapped intertidal extent before proposing a live proof target; single-date NDWI already separates wet margins from dry land.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [Frontiers study of Yellow River Delta tidal-flat dynamics](https://www.frontiersin.org/journals/marine-science/articles/10.3389/fmars.2023.1259081/full)

---

<a id="wdptzi"></a>
### WDPTZI - Peat Moisture Transition Proxy

- **Domain:** Wetland & Peatland (`wetland`)
- **Capability role:** component in Wetland Hydrology
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Spatial gradient magnitude or edge detector applied to a co-registered peat-moisture surface
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script is per-pixel and does not calculate a Sobel operator or neighborhood gradient.

**Intended use and inference limit.** Compare the retained moisture-transition gate across dates over mapped peatland margins before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [The Cryosphere study of Western Siberian thermokarst lake waters](https://tc.copernicus.org/articles/8/1177/2014/tc-8-1177-2014.pdf)

---


## Wetland Vegetation Structure

- **Family ID:** `wetland-vegetation`
- **Records:** 2 (1 primary; 1 variant)

<a id="ipvsi"></a>
### IPVSI - Dense-Canopy Red-Edge Ratio Context

- **Domain:** Wetland & Peatland (`wetland`)
- **Capability role:** primary in Wetland Vegetation Structure
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 seasonal
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Seasonal multi-date Phragmites discrimination calibrated to mapped stands of invasive and native marsh vegetation
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script is single-date, not seasonal. It gates on dense green canopy and displays the red-edge-to-NDVI ratio above a fixed offset. Dense monoculture and species-diverse marsh are not separated by this expression alone; the ratio responds to canopy density and chlorophyll, which many wetland species share.

**Intended use and inference limit.** Compare the retained dense-canopy red-edge ratio with mapped Phragmites stands, cropland, and suburban tree cover before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [Great Lakes Phragmites Collaborative](https://www.greatlakesphragmites.net/)

---

<a id="wvtdi"></a>
### WVTDI - Wetland Vegetation-Water Balance Context

- **Domain:** Wetland & Peatland (`wetland`)
- **Capability role:** variant in Wetland Vegetation Structure
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M2 - Non-live executable formula
- **Formula status:** Executable but non-live
- **Required inputs:** Sentinel-2 time series
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Multi-date wetland vegetation-type classification calibrated to surveyed sedge, rush, forb, and reed communities
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** The retained script is a single-date weighted sum of greenness and wetness inside a wet-vegetation gate. It produces a continuous vegetation-water balance score, not a vegetation-type class, and the weights are unfitted design choices rather than calibrated coefficients.

**Intended use and inference limit.** Compare the retained vegetation-water balance with surveyed wetland vegetation before proposing a live proof target.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** [Tour du Valat Research Institute / Camargue](https://tourduvalat.org/en/)

---


## Hyperspectral Materials

- **Family ID:** `hyperspectral-materials`
- **Records:** 5 (5 research-model)

<a id="cmsti"></a>
### CMSTI - Clay-Mineral Absorption-Position Model

- **Domain:** Hyperspectral-Enabled (`hyperspectral`)
- **Capability role:** research-model in Hyperspectral Materials
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Spectral fitting required
- **Required inputs:** EMIT
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Mineral classification f(λ_min, feature shape, spectral library, mixture model, uncertainty)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Fitted wavelength and classification uncertainty
- **Calibration:** Uncalibrated

**Physical rationale.** An approximately 8 nm target shift is comparable to EMIT sampling and cannot be treated as a direct one-channel minimum. Spectral fitting, signal-to-noise, mixtures, and wavelength uncertainty are required.

**Intended use and inference limit.** Defines a falsifiable clay-mineral separability experiment.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="afcdi"></a>
### AFCDI - Chrysotile Absorption-Contrast Specification

**Former v3 name:** Asbestos Fiber Chrysotile Detection Index

- **Domain:** Hyperspectral-Enabled (`hyperspectral`)
- **Capability role:** research-model in Hyperspectral Materials
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** EMIT + PRISMA
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
depth(2317nm) / depth(2387nm)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Mg–OH absorption from serpentine minerals can alter reflectance across the 2.3-to-2.4-micrometre region, with partly overlapping mineral signatures. The proposed feature compares spectral absorption depths near 2317 and 2387 nanometres. It does not establish chrysotile identity or airborne fibre exposure.

**Intended use and inference limit.** Evaluate spectral-library separability and compare candidate surfaces with mineralogical sampling.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="scfgosi"></a>
### SCFGOSI - Soil Carbon Functional Group Oxidation State Index

- **Domain:** Hyperspectral-Enabled (`hyperspectral`)
- **Capability role:** research-model in Hyperspectral Materials
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** EMIT + EnMAP
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
depth(1730nm) / (1−mean_reflectance_400-2500nm)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Aliphatic C–H groups can contribute near-infrared absorption while aromatic-rich and charred material can darken a surface spectrum. The proposed feature divides the 1730-nanometre band depth by one minus mean reflectance from 400 to 2500 nanometres. Other constituents contribute to the same spectrum, so this feature cannot retrieve carbon-pool proportions or turnover.

**Intended use and inference limit.** Compare the feature with laboratory carbon fractions across soil types.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="reenbi"></a>
### REENBI - REE Neodymium Band-Depth Feature

- **Domain:** Hyperspectral-Enabled (`hyperspectral`)
- **Capability role:** research-model in Hyperspectral Materials
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Continuum-removal specification
- **Required inputs:** EnMAP
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Rc803 = linearly interpolated continuum between validated shoulders; interpret through mixture and field tests
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Dimensionless continuum-removed band depth
- **Calibration:** Uncalibrated

**Physical rationale.** The prior denominator incorrectly added a shoulder reflectance to an interpolated continuum. Standard continuum removal uses the continuum value at the feature center.

**Intended use and inference limit.** Candidate neodymium absorption feature for spectral-library and field validation.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="epcase"></a>
### EPCASE - EnMAP Porphyry Cu Alteration Sequence Index

- **Domain:** Hyperspectral-Enabled (`hyperspectral`)
- **Capability role:** research-model in Hyperspectral Materials
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** EnMAP
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
SAM distance to porphyry alteration sequence endmember
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Porphyry hydrothermal systems can develop alteration assemblages with different SWIR spectra, and the zonation varies between deposits. The proposed method compares imaging-spectroscopy pixels with alteration endmembers using spectral angle. A spectral match cannot establish a fixed zoning sequence, resolve all potassic assemblages, or establish copper grade.

**Intended use and inference limit.** Use candidate alteration spectra to select areas for geological field review.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---


## Atmospheric Methane & Carbon

- **Family ID:** `atmospheric-carbon`
- **Records:** 2 (2 research-model)

<a id="mpssfi"></a>
### MPSSFI - Methane Matched-Filter Research Specification

- **Domain:** Hyperspectral-Enabled (`hyperspectral`)
- **Capability role:** research-model in Atmospheric Methane & Carbon
- **Contribution:** C2 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Atmospheric retrieval required
- **Required inputs:** EMIT
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Plume/background retrieval followed by wind-informed flux estimation and uncertainty
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Column enhancement; flux only after wind-informed inversion
- **Calibration:** Uncalibrated

**Physical rationale.** A three-band surface-reflectance depth at 1667 nm is not a robust atmospheric methane retrieval and does not isolate water vapor or carbon dioxide by itself.

**Intended use and inference limit.** Specifies an imaging-spectroscopy methane workflow consistent with plume retrieval practice.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="tseai"></a>
### TSEAI - Methane Inventory Residual Research Model

- **Domain:** Cross-Sensor Fusion (`crosssensor`)
- **Capability role:** research-model in Atmospheric Methane & Carbon
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Transport inversion required
- **Required inputs:** S5P TROPOMI + S2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
Source posterior p(source | residual, transport, inventory, land-cover prior, uncertainty)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Concentration residual; source flux only after inversion
- **Calibration:** Uncalibrated

**Physical rationale.** XCH4 concentration cannot be divided by land-cover fractions and emission factors with incompatible units. Land cover is a prior; attribution requires transport and uncertainty.

**Intended use and inference limit.** Defines the residual and evidence required for methane-source attribution.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---


## Cross-Sensor Decision Models

- **Family ID:** `cross-sensor-systems`
- **Records:** 5 (5 research-model)

<a id="issai"></a>
### ISSAI - ICESat-2 + Sentinel-1 Subsidence Attribution Index

- **Domain:** Cross-Sensor Fusion (`crosssensor`)
- **Capability role:** research-model in Cross-Sensor Decision Models
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** ICESat-2 + S1 + S2
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
(ICESat2_dZ/dt − InSAR_LOS_vertical) / ICESat2_dZ/dt
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Lidar elevation change and radar line-of-sight deformation may diverge where their sampled surfaces, geometry, or time windows differ. The proposed ratio normalises the difference between ICESat-2 elevation change and a vertically interpreted InSAR estimate by the lidar rate. A discrepancy cannot identify the cause of subsidence, and a small lidar rate makes the ratio unstable.

**Intended use and inference limit.** Inspect mismatches after reconciling time windows, spatial support, and viewing geometry.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="geawsi"></a>
### GEAWSI - GRACE-FO + ECOSTRESS Agricultural Water Stress Index

- **Domain:** Cross-Sensor Fusion (`crosssensor`)
- **Capability role:** research-model in Cross-Sensor Decision Models
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** GRACE-FO + ECOSTRESS
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
(ET_ecostress / PET_estimate) × TWS_anomaly_sign
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Crop evapotranspiration can fall below potential under water limitation while regional water storage may decline during a broader deficit. The proposed feature combines the ECOSTRESS evapotranspiration-to-potential ratio with the sign of the GRACE-FO total-water-storage anomaly. Total water storage includes several compartments, so a negative anomaly does not establish groundwater depletion at a field or an aquifer.

**Intended use and inference limit.** Review where crop water-stress context coincides with regional storage change.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="emsmmi"></a>
### EMSMMI - EMIT Mineral + Sentinel-1 Soil Moisture Index

- **Domain:** Cross-Sensor Fusion (`crosssensor`)
- **Capability role:** research-model in Cross-Sensor Decision Models
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** EMIT + S1
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
VWC_S1_raw / (1 + clay_fraction_EMIT × clay_dielectric_correction)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Clay mineralogy can affect the dielectric relation between soil water and C-band backscatter, so a clay-fraction feature may help condition a retrieval. The proposed workflow adjusts a radar soil-water estimate using a clay-fraction correction term. The sign and size of any correction require calibration and do not establish a global accuracy gain.

**Intended use and inference limit.** Compare the correction with local soil-moisture and mineral measurements.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="snuvqi"></a>
### SNUVQI - NO₂ + Sentinel-2 Urban Vegetation Air Quality Index

- **Domain:** Cross-Sensor Fusion (`crosssensor`)
- **Capability role:** research-model in Cross-Sensor Decision Models
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Formula specified; not implemented in Atlas
- **Required inputs:** TROPOMI + S2 + ERA5
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
NO2_TROPOMI_downscaled − f(NDVI_S2, wind_ERA5)
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Uncalibrated dimensionless screening score
- **Calibration:** Uncalibrated

**Physical rationale.** Hypothesis: Urban vegetation can influence deposition and airflow, and wind can redistribute nitrogen dioxide across the observed column. The proposed workflow subtracts a vegetation-and-wind model from downscaled TROPOMI column nitrogen dioxide. The residual does not resolve neighbourhood exposure or isolate a causal benefit from trees.

**Intended use and inference limit.** Test residuals against ground monitors and independent emissions information.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

<a id="puenpi"></a>
### PUENPI - Coastal Wetland Carbon-Budget Research Model

- **Domain:** Cross-Sensor Fusion (`crosssensor`)
- **Capability role:** research-model in Cross-Sensor Decision Models
- **Contribution:** C1 - Provisional; entry-level prior-art review pending
- **Maturity:** M1 - Specified concept or retired formula
- **Formula status:** Carbon-budget model required
- **Required inputs:** PACE OCI + ECOSTRESS
- **Formula version:** 2.0

**Proposed formula or workflow**

```text
All components harmonized to common carbon units, spatial support, interval, and system boundary
```

**Implemented or retained legacy formula**

```text
Not implemented in the current Atlas release.
```

- **Temporal operator:** Declared workflow; not implemented in Atlas
- **Spatial operator:** Declared workflow; not implemented in Atlas
- **Units:** Carbon per area per time after harmonization
- **Calibration:** Uncalibrated

**Physical rationale.** The prior expression subtracted aquatic primary production and mixed products with incompatible meanings and supports. A coastal carbon budget requires an explicit system boundary and sign convention.

**Intended use and inference limit.** Defines the accounting structure needed before combining PACE and thermal/ecosystem products.

**Evidence and validation.** Context location only. Not independently evaluated (below V1).

**Context source.** No context source recorded in the governed supplement.

---

## Reproducibility

Regenerate this document from the governed supplement:

```bash
python3 scripts/generate_gsia_v2_formula_catalog.py \
  preprint/gsia_preprint_v4.9_status_supplement_2026-12-17.csv \
  formulas/gsia-v2-formula-catalog.md
```

The generator fails if record counts, maturity counts, method-role counts, capability-family counts, unique identifiers, or the Atlas publication boundary do not match the governed release.
