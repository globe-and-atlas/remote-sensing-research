# GSIA preprint files

## 2026-12-17 — v4.9 withdraws TFIDI

The [v4.9 supplement](gsia_preprint_v4.9_status_supplement_2026-12-17.csv) changes one row from v4.8. TFIDI moves to context-only (M2), and its evalscript is retained unchanged. Its required input now reads Sentinel-2, as for the other withdrawn Sentinel-2 records.

A second round of the reference-map test scored the three records whose overlay differed most from a simpler rival. TFIDI and NDWI were scored against JRC Global Surface Water at three sites: the Yellow River Delta gallery scene, the Wadden Sea at Schiermonnikoog and the Bay of Mont-Saint-Michel. The target was ground that is sometimes under water. TFIDI showed nothing over 69% to 84% of it, and its separation from dry land (AUC 0.577 to 0.655) was far below NDWI's (0.820 to 0.997).

The other two stay live. HSAI beat BSI at two of three sites, but plain low NDVI beat HSAI at all three. PCADI's scores were close to chance, and the reference map could not separate dark asphalt from bright concrete. Rules and results are in the [Limn Atlas evidence folder](https://github.com/globe-and-atlas/limn-atlas/tree/main/docs/evidence).

The viewer now has **16 live records**, with **15 strong of 16** and one moderate. There are 75 non-live records (37 M2 and 38 M1). The other 90 rows are identical to v4.8, and so is the [script sidecar](gsia_preprint_v4.9_status_supplement_2026-12-17.scripts.json).

## 2026-12-17 — v4.8 withdraws MEPSI

The [v4.8 supplement](gsia_preprint_v4.8_status_supplement_2026-12-17.csv) changes one row from v4.7. MEPSI moves to context-only (M2), and its evalscript is retained unchanged.

MEPSI and its simpler rival, NDWI, were scored against JRC Global Surface Water at three sites: the West Siberian gallery scene, the Yukon–Kuskokwim Delta and the North Dakota prairie potholes. MEPSI showed nothing over 62% to 98% of permanent water. Its separation of water from land (AUC 0.511 to 0.688) was far below NDWI's (0.978 to 1.000). Its chlorophyll gate rejects dark tundra lakes, where red and red-edge reflectance are both near 0.01, and its vegetation gate rejects green prairie lakes. The rules, written before scoring, and the results are in the [Limn Atlas evidence folder](https://github.com/globe-and-atlas/limn-atlas/tree/main/docs/evidence).

The viewer now has **17 live records**, with **16 strong of 17** and one moderate. There are 74 non-live records (36 M2 and 38 M1). The other 90 rows are identical to v4.7, and so is the [script sidecar](gsia_preprint_v4.8_status_supplement_2026-12-17.scripts.json). CCTTI was tested the same way against the USDA Cropland Data Layer. It lost narrowly to NDVI at two sites and tied at the third, so it stays live as demonstrated.

## 2026-12-15 — v4.7 withdraws four records

The [v4.7 supplement](gsia_preprint_v4.7_status_supplement_2026-12-15.csv) changes five rows from v4.6. A second AI-assisted review of the 22 live records found four whose overlay did not support the record's purpose. They are now context-only (M2), and their evalscripts are retained unchanged:

- **MHSSP.** Followed the turbid Mississippi River plume, not oxygen-poor wetland surfaces.
- **LRD-VSI.** Lit ordinary ponds and the river near the Seneca Meadows landfill.
- **LFGVI.** Lit the bare surface of the landfill and bare lots in town, not stressed vegetation.
- **RRFI.** Lit dry open ground across the Santa Fe frame, not the river corridor.

SACI stays live. Its wording now says that smoke and desert dust both raise the aerosol index.

The viewer now has **18 live records**, with **17 strong of 18** and one moderate. There are 73 non-live records (35 M2 and 38 M1). The other 86 rows are identical to v4.6, and so is the [script sidecar](gsia_preprint_v4.7_status_supplement_2026-12-15.scripts.json).

The viewer also gives each live record an evidence level. This supplement has no column for it. BH-DFSI and CD-UAI are cross-site tested, eight records are demonstrated, and eight are experimental. No record reaches V1, and simpler standard methods did as well or better overall on both cross-site records. The tables are in the [Limn Atlas evidence folder](https://github.com/globe-and-atlas/limn-atlas/tree/main/docs/evidence).

## 2026-12-14 — v4.6 restores KCDSI

The [v4.6 supplement](gsia_preprint_v4.6_status_supplement_2026-12-14.csv) changes one row from v4.5. KCDSI returns to live (M3) with a new bookmark on the Pebble Beach and Carmel Bay coast of the Monterey Peninsula, zoom 13, window end October 20, 2021.

The v4.5 demotion was a test-design error. KCDSI had been judged on a bay-wide frame at zoom 10 that held almost no kelp, where the response followed the sandy shoreline. In the closer frame the overlay marks patches just off the rocky headlands and coves where kelp canopy grows. The same patches appear in an October 2020 scene. A March 2021 scene with heavy swell lit open water across the frame, so rough water also responds. TPERI was re-run at zoom 13 at two sites as a check on the same error and stayed blank.

The viewer now has **22 live records**, with **20 strong of 22** and two moderate. There are 69 non-live records (31 M2 and 38 M1). The other 90 rows are byte-identical to v4.5, and the [script sidecar](gsia_preprint_v4.6_status_supplement_2026-12-14.scripts.json) is identical. The eleven remaining v4.5 demotions each have one frame on the Limn Atlas "What failed" page showing what the retained script lit. The match was judged by one reviewer.

## 2026-12-14 — v4.5 demotions and a wider bookmark search

The [v4.5 supplement](gsia_preprint_v4.5_status_supplement_2026-12-14.csv) changes fifteen rows from v4.4. Fifteen live Sentinel-2 records had not matched their target in the v4.4 review. Twelve are demoted here, and three moved to a bookmark where the overlay follows the named surface.

Twelve records are now context-only (M2, executable but non-live). Their evalscripts are retained unchanged. Seven lit something other than their target at every date and site tested for v4.4:

- **TDR-ASI.** Lit the dry landscape around Cerro de Pasco and left the mine dark. The Rio Tinto mines in Spain gave the same result.
- **CBSDI.** Lit sensor stripes over open water. It stayed blank over mapped reef at Heron Island and Lizard Island.
- **FCLI.** Lit roads and paved surfaces around Addicks Reservoir.
- **IPVSI.** Lit cropland at the Detroit River and suburbs at the Great Salt Lake marshes.
- **KCDSI.** Followed the surf line along Monterey Bay.
- **WDPTZI.** Changed sharply between nearby dates over the same peatland.
- **EPDI.** Lit only the edge of the Pajaro sediment plume.

Eight more records were then searched across 86 site and date candidates, of which 68 rendered. Five still did not match and are also demoted:

- **TPERI.** Lit river sandbars in the Lena Delta and stayed blank over thermokarst ponds at four Arctic sites.
- **SMPDI.** Lit speckle, cloud edges, and shallows. Off Qingdao it left the visible floating Ulva mats dark.
- **SABSI.** Lit all bright snow. Its brightness gate excludes the darker ice of the Greenland dark zone.
- **LISI.** Separated closed forest from clearings at Barro Colorado Island and Tapajós, with no response specific to lianas.
- **DLPEHI.** Nearly blank over eastern Ethiopia on four dates, and one uniform class over bare plains near Marsabit.

The other three moved:

- **HSAI.** Same Houston frame, window end moved to August 20, 2023. The 2021 window had one cloudy covering pass.
- **PCEI.** Moved from the Hudson Bay Lowlands to industrial milled-peat bogs in County Offaly, Ireland, window end June 30, 2018.
- **CD-UAI.** Moved from the Pearl River estuary to Atchafalaya Bay, Louisiana, window end February 20, 2022. It now scores strong.

The viewer now has **21 live records**, with **19 strong of 21** and two moderate. There are 70 non-live records (32 M2 and 38 M1). This reverses the v3 claim of 37 live records further and needs to be reflected in any revised preprint. The [script sidecar](gsia_preprint_v4.5_status_supplement_2026-12-14.scripts.json) is identical to v4.4. The other 76 rows are byte-identical to v4.4 and all rows keep the inherited snapshot metadata.

The visual match was judged by one reviewer, and the failed candidates were each rendered once with a repeat check. ESS Open Archive continues to publish the v3 preprint.

## 2026-12-14 — v4.4 bookmark changes after visual review

The [v4.4 supplement](gsia_preprint_v4.4_status_supplement_2026-12-14.csv) changes seven rows from v4.3. Every live Sentinel-2 record was rendered from one pinned scene and compared with True Color of the same scene. These seven bookmarks moved because the earlier frame was cloudy, hazy, or lit something other than the named surface.

- **MEPSI.** Same West Siberian frame, window end moved to September 27, 2021. The overlay marks the pale shallow lakes.
- **TFIDI.** Same Yellow River Delta frame, window end moved to September 8, 2021, a cloud-free scene.
- **CCTTI.** Same Illinois frame, window end moved to March 15, 2022. The pinned scene is March 9, 2022.
- **LFGVI.** Moved from Fresh Kills to the Seneca Meadows landfill, New York. The Fresh Kills frame lit tidal water and housing.
- **LRD-VSI.** Moved from Newtown Creek to the ponds beside Seneca Meadows. The formula responds to any open water, and the earlier frame lit the whole East River.
- **PCADI.** Moved from Detroit to Phoenix Sky Harbor. Dark water passes the same gate, so the Detroit frame lit the Detroit River.
- **WDA-CSI.** Moved to the boundary between the Everglades Agricultural Area and the marsh. The earlier frame lit the urban strip.

Display values for these seven rows were measured on the scene-pinned gallery render, not on a WMS window. PCADI and LRD-VSI score moderate, so the viewer has **27 strong of 33** and six moderate. Formulas, evalscripts and maturity are unchanged, and the [script sidecar](gsia_preprint_v4.4_status_supplement_2026-12-14.scripts.json) is identical to v4.3. The other 84 rows are byte-identical to v4.3 and all rows keep the inherited snapshot metadata.

The visual match was judged by one reviewer. Fifteen other live Sentinel-2 records did not match their target at any tested date or site and keep their v4.3 bookmarks. ESS Open Archive continues to publish the v3 preprint.

## 2026-12-08 — v4.3 wider bookmark search

The [v4.3 supplement](gsia_preprint_v4.3_status_supplement_2026-12-08.csv) includes the fixed TT-API bookmark at the FM2 thaw slump on the Peel Plateau. The August 5, 2021 window scored strong at 5.387% visible and 2.361% high. Matched True Color shows the signal along exposed slump terrain and part of its debris tongue. [Peel Plateau field study](https://www.frontiersin.org/journals/earth-science/articles/10.3389/feart.2021.642675/full)

Four records moved from M3 to M2. Their bookmarks remain documented context sites and their evalscripts are retained. The reasons are based on the former bookmark display results and the wider candidate review.

- **OWSI.** The Gulf bookmark was blank at 0% visible and high. None of 12 sourced v4.3 trials matched a slick. The glint-aware trial failed the held-out scene and reached 1.467% on the cloudy Atlantic control.
- **MP-PDI.** X-Press Pearl was weak at 8.734% visible and 0.008% high. The strong Durban candidate lit urban land, the shoreline, and broad water texture.
- **PDCSI.** Pará was weak at 0.567% visible and 0.230% high. Only 0.40% of high-signal pixels fell inside the DETER alert polygon in the strongest alternative.
- **WVTDI.** The Camargue was weak at 0.163% visible and 0.147% high. The best Everglades candidate remained moderate at 0.439% visible and 0.406% high.

The viewer now has **33 live records**, with **29 strong of 33** and four moderate. There are 58 non-live records. This demotion reverses the v3/v4 claim of 37 live records and needs to be reflected in the next ESS Open Archive correction. The published v3 package remains a dated snapshot. The [script sidecar](gsia_preprint_v4.3_status_supplement_2026-12-08.scripts.json) is unchanged. Display results provide no independent validation.

The current viewer is Atlas commit `a7cf94da7e93c9c37b494b254fae304a82b195b4`. The FM2 bookmark was introduced in `e5d2b85`. The CSV retains the inherited snapshot metadata for the unaffected rows. ESS Open Archive continues to publish the v3 preprint.

## 2026-12-08 — v4.2 OWSI surface contrast

The [v4.2 supplement](gsia_preprint_v4.2_status_supplement_2026-12-08.csv) changes only the OWSI row from v4.1. The new evalscript uses fixed water and SWIR reflectance gates, rejects high near-infrared values as a precaution against strong glint, and displays elevated SWIR1:SWIR2 contrast. Visibility was 0.006%, 0%, and 0% on three clean open-water frames. No positive correspondence passed visual review in six sourced spill-scene attempts. A cloudy exploratory frame retained 1.455% visible signal.

The bookmark remains in the Gulf of Mexico with a 2016-05-15 search-window end. Targeted WMS QC returned blank at 0% visible and high in a sparsely covered frame. The overlay cannot establish oil presence, thickness, or age.

The viewer implementation is Atlas commit `10f782f61aba81111f08248f0d6420016acced4f`. The [script hash sidecar](gsia_preprint_v4.2_status_supplement_2026-12-08.scripts.json) changes only the OWSI hash. The CSV preserves the inherited v4.1 audit-date and source-commit fields as baseline provenance. ESS Open Archive continues to publish the v3 preprint.

## 2026-12-08 — v4.1 display QC

The [v4.1 supplement](gsia_preprint_v4.1_status_supplement_2026-12-08.csv) adds display QC for the 37 live records, run against the current evalscripts through Sentinel Hub WMS. Two context search-window end dates moved to a nearby date where the original window was cloud-masked: LRD-VSI to 2021-06-30 and LISI to 2021-06-02. Visual review confirmed that the LRD-VSI overlay follows Newtown Creek and the East River. The LISI overlay is a continuous canopy gradient, not a liana-specific target.

Two other candidate re-dates were rejected after visual review. KCDSI at 2021-10-31 scored strong, but its pixels followed open-water cloud edges and sensor striping rather than near-shore kelp. OWSI at 2016-03-16 scored strong at 99.88% visible, but it lit almost the entire open-water frame across a scene seam, with no slick footprint. Both keep their v4 dates. The OWSI evalscript needs a low-signal floor and a clean-water baseline before its display score means anything.

Four bookmarks remain unresolved: MP-PDI at X-Press Pearl (2021-06-02), TT-API in West Siberia (2021-09-30), PDCSI in Pará (2021-05-18) and WVTDI in the Camargue (2021-05-02). The nearby strong MP-PDI date predates the spill. A post-event Durban candidate scored strong, but its brightest response followed built-up land, shoreline edges and clouds. The best TT-API, PDCSI and WVTDI alternatives scored moderate.

Verdicts: 28 strong; 4 moderate (EPDI, CD-UAI, TPERI, KCDSI); 4 weak (MP-PDI, PDCSI, WVTDI, OWSI); 1 blank (TT-API). A verdict measures visible overlay signal only. It is not accuracy, validation, target attribution or acquisition-time confirmation.

## 2026-12-08 — v4 viewer correction

The [v4 supplement](gsia_preprint_v4_status_supplement_2026-12-08.csv) revises the viewer record wording and formula descriptions. The 91 record IDs, maturity levels, and live status are unchanged. The v4 record correction leaves the immediately preceding viewer’s evalscripts intact. All 37 live evalscript hashes differ from the frozen v3 supplement, so v4 omits the historical display QC scores for those rows. The preprint on ESS Open Archive remains v3. The correction retains the following v3 names in the `v3_name` alias column.

| Record | v3 name | v4 name |
|---|---|---|
| PCSII | Pyroconvection Detection Index | Thermal–Aerosol Pyroconvection Context |
| SLSDI | Selective Logging Scar Detection Index | Forest Canopy-Gap Context Specification |
| AFCDI | Asbestos Fiber Chrysotile Detection Index | Chrysotile Absorption-Contrast Specification |
| APRI | Aflatoxin Pre-Harvest Risk Index | Crop Heat and Wetness Stress Specification |
| PDCSI | Pre-Deforestation Canopy Stress Index | Canopy Red-Edge Ratio Contrast |
| CCTTI | Cover Crop Termination Timing Index | Single-Scene Cover Greenness and Bare-Soil Contrast |
| PCEI | Peat Carbon Exposure Index | Low-Greenness Dry-Surface Contrast |

## Current version 3 submission package

Frozen, checksummed, and pinned to the immutable tag `gsia-v3-submission`
(commit `0d79cd1`). Version 3 is the current published preprint edition.

| File | Purpose | In deposit |
|---|---|---|
| [`gsia_preprint_v3_submission_2026-07-26.pdf`](gsia_preprint_v3_submission_2026-07-26.pdf) | Rendered submission manuscript | yes |
| [`gsia_preprint_v3_status_supplement_2026-07-25.csv`](gsia_preprint_v3_status_supplement_2026-07-25.csv) | Authoritative machine-readable status and method-specification supplement for all 91 records | yes |
| [`gsia_preprint_v2_erratum_2026-07-25.md`](gsia_preprint_v2_erratum_2026-07-25.md) | Version 2 to version 3 correction record | yes |
| [`../analysis/band-algebra/audit_summary.json`](../analysis/band-algebra/audit_summary.json) | Machine-readable audit summary and pinned source metadata | yes |
| [`../analysis/band-algebra/candidate_formula_space.csv`](../analysis/band-algebra/candidate_formula_space.csv) | Enumerated six-family candidate space | yes |
| [`../analysis/band-algebra/known_index_crosswalk.csv`](../analysis/band-algebra/known_index_crosswalk.csv) | Exact-equation established-index crosswalk | yes |
| [`../analysis/band-algebra/gsia_registry_applicability.csv`](../analysis/band-algebra/gsia_registry_applicability.csv) | Record-level applicability classification | yes |
| [`gsia_preprint_v3_submission_manuscript_2026-07-25.md`](gsia_preprint_v3_submission_manuscript_2026-07-25.md) | Current editable manuscript source | repo |
| [`gsia_preprint_v3_submission_manifest_2026-07-26.md`](gsia_preprint_v3_submission_manifest_2026-07-26.md) | Frozen package inventory, checksums, verification results, limits, and upload checklist | repo |
| [`../analysis/band-algebra/audit_report.md`](../analysis/band-algebra/audit_report.md) | Structural Sentinel-2 band-algebra methods, results, applicability, and limits | repo |
| [`../formulas/gsia-v2-formula-catalog.md`](../formulas/gsia-v2-formula-catalog.md) | Human-readable method-specification presentation of the same 91 governed records | repo |
| [`../scripts/audit_band_algebra.py`](../scripts/audit_band_algebra.py) | Reproducible structural-audit script | repo |
| [`../scripts/render_gsia_preprint.py`](../scripts/render_gsia_preprint.py) | Reproducible Markdown-to-PDF renderer | repo |
| [`../tests/test_band_algebra_audit.py`](../tests/test_band_algebra_audit.py) | Seven structural-audit regression tests | repo |
| [`../analysis/band-algebra/requirements.txt`](../analysis/band-algebra/requirements.txt) | Reference NumPy environment | repo |

The seven files marked `yes` belong in the archive deposit and are uploaded
together. Those marked `repo` are hosted here and cited from the manuscript
against the pinned tag. SHA-256 checksums for all fifteen are recorded in the
submission manifest.

The version 3 PDF has been rendered and visually verified. Every registry and structural-audit link in the manuscript is pinned to the immutable tag `gsia-v3-submission`, and all twelve resolve. The earlier `gsia-v3-preprint` tag predates corrections to the formula catalog and erratum and is retained unmoved for provenance only.

Version 3 is deposited and live on ESS Open Archive as of 5 August 2026:
[10.22541/essoar.15004217/v3](https://doi.org/10.22541/essoar.15004217/v3).

## Archival record and citation

Cite the archived code and registry through the Zenodo concept DOI
[10.5281/zenodo.20400743](https://doi.org/10.5281/zenodo.20400743), which always
resolves to the current edition. The version 1 record
[10.5281/zenodo.20400744](https://doi.org/10.5281/zenodo.20400744) is a permanent
version DOI and is retained as the historical pointer.

## Superseded version 2 package

The version 2 PDF, manuscript, supplement, and manifest are retained for provenance. Version 3 folds in the 25 July implementation corrections and 26 July structural audit, and supersedes version 2 as the current edition.

## Historical version 1

`gsia_preprint_v1.md` and `gsia_preprint_v1.pdf` are retained for provenance. Their catalog-wide novelty framing, T1/T2/T3 taxonomy, index count, formula names, and scientific status have been superseded and should not be cited as current.

## Publication boundary

This preprint package covers only the 91-record Global Spectral Index Atlas. Original Limn produced-water formulas, evidence, results, and case studies are outside scope.
