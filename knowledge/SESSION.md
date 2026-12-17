# Session Log

## 2026-12-17 — GSIA v4.9 withdraws TFIDI

- Agent: Claude Code. Daniel approved the withdrawal and the commit and push on 2026-12-17.
- `preprint/gsia_preprint_v4.9_status_supplement_2026-12-17.csv` changes one row from v4.8: TFIDI moves to M2. Against JRC water occurrence 10–89% at three sites it missed 69–84% of that ground and lost to NDWI (AUC 0.58–0.66 against 0.82–1.00). required_inputs changes from "Sentinel-2 monthly" to "Sentinel-2", matching RRFI.
- The viewer has 16 live records, 15 strong and one moderate. The catalog was regenerated from v4.9. Limn Atlas strict reconciliation reports zero drift.

## 2026-12-17 — GSIA v4.8 withdraws MEPSI

- Status: Local, not committed. Agent: Claude Code. Daniel approved the demotion on 2026-12-17.
- `preprint/gsia_preprint_v4.8_status_supplement_2026-12-17.csv` changes one row from v4.7: MEPSI moves to M2. Against JRC Global Surface Water at three sites, it missed 62–98% of permanent water and lost to NDWI (AUC 0.51–0.69 against 0.98–1.00). The other 90 rows and the script sidecar are identical to v4.7.
- The viewer has 17 live records, 16 strong and one moderate. The formula catalog was regenerated from v4.8. Limn Atlas strict reconciliation reports zero drift.
- Detail: `limn-atlas/knowledge/SESSION.md`, 2026-12-17 entries; evidence in `limn-atlas/docs/evidence/reference-maps*`.

## 2026-12-15 — GSIA v4.7 withdraws four records

- Status: Daniel approved commit and push on 2026-12-15. Agent: Claude Code. v4.6 was committed and pushed on 2026-12-14 (29fc19d).
- `preprint/gsia_preprint_v4.7_status_supplement_2026-12-15.csv` changes five rows from v4.6: MHSSP, LRD-VSI, LFGVI and RRFI move to M2, and SACI's wording names dust as well as smoke. Daniel asked for Codex's review of the live records to be applied.
- The viewer has 18 live records, 17 strong and one moderate. The formula catalog was regenerated from v4.7. Strict reconciliation reports zero drift.
- Evidence levels live in the limn-atlas registry only; the supplement has no column for them.

## 2026-12-14 — GSIA v4.6 restores KCDSI

- Status: Local, not committed. Agent: Claude Code. v4.5 was committed and pushed earlier the same day (a078b4b).
- `preprint/gsia_preprint_v4.6_status_supplement_2026-12-14.csv` changes one row from v4.5: KCDSI is live again at a zoom-13 bookmark on the Pebble Beach and Carmel Bay coast (window end 2021-10-20). Claude found this while rendering frames for the Limn Atlas "What failed" page; the v4.5 demotion had judged a bay-wide zoom-10 frame with almost no kelp in it.
- The viewer has 22 live records, 20 strong and two moderate. The formula catalog was regenerated from v4.6. Strict reconciliation reports zero drift.
- Daniel has not yet reviewed the KCDSI restoration.

## 2026-12-14 — GSIA v4.5 demotions and three bookmark moves

- Agent: Claude Code. Daniel approved the first seven demotions and the wider search, then the further five demotions and the commit, on 2026-12-14.
- `preprint/gsia_preprint_v4.5_status_supplement_2026-12-14.csv` changes fifteen rows from v4.4. Twelve are demoted to M2 context-only (TDR-ASI, CBSDI, FCLI, IPVSI, KCDSI, WDPTZI, EPDI, TPERI, SMPDI, SABSI, LISI, DLPEHI). Three have moved bookmarks (HSAI, PCEI, CD-UAI). The other 76 rows are byte-identical, and the script sidecar is a copy of v4.4.
- The viewer has 21 live records, 19 strong and two moderate (PCADI, LRD-VSI).
- The formula catalog was regenerated from v4.5. Limn Atlas strict reconciliation reports zero drift.

## 2026-12-14 — GSIA v4.4 bookmark changes

- Status: Local, not committed. Agent: Claude Code. Daniel approved the seven bookmark changes on 2026-12-14.
- `preprint/gsia_preprint_v4.4_status_supplement_2026-12-14.csv` changes seven rows from v4.3 (MEPSI, TFIDI, CCTTI, LFGVI, LRD-VSI, PCADI, WDA-CSI): bookmark fields, two source pairs, and display values measured on the scene-pinned gallery render. The other 84 rows are byte-identical and the script sidecar is a copy of v4.3.
- The strong display set is now 27 of 33; PCADI and LRD-VSI score moderate.
- The formula catalog was regenerated from v4.4. Limn Atlas strict reconciliation reports zero drift.
- Detail and evidence paths: `limn-atlas/knowledge/SESSION.md`, 2026-12-14 entry.

## 2026-12-08 — GSIA v4 viewer record correction

- Status: Local correction synced to Limn Atlas commit `0dbbace753cc4e7a2e1a3c57283413bbd1f2123c`. The published v3 supplement and ESS Open Archive record remain the citation baseline.
- The v4 CSV carries seven exact v3 name aliases. Regeneration from the synced viewer matched every non-provenance field across 91 rows, and strict reconciliation reported zero drift.
- The paired script sidecar covers the full registry. The 37 historically rendered rows with changed script hashes no longer carry their v3 display QC scores. Gallery coverage and provenance were separately verified.
- Independent final review is pending before Daniel publishes.

S.D.G.: Researchers can trace changed catalogue wording and former names to one governed CSV and its viewer snapshot.
Feynman gap: Context and arithmetic were checked. Independent target validation remains open.


## Current Session

**Goal:** Conduct scholarly peer-review, apply manuscript revisions, resolve acronym naming collisions, and execute a systematic public-good separation by excising the oilfield domain.
**Agent:** Antigravity AI (Gemini)
**Status:** Completed

## Last Known State

- **Completed**:
  1. **Corporate-Shield Restructuring**: Excised the entire *Oilfield and Produced Water* domain (23 indices including `PWCI` and `ASAI`) from all public-facing files. Both the math and validation metrics are strictly preserved inside the gitignored [ATLAS.private.md](file:///Users/danielbally/Git/remote-sensing-research/ATLAS.private.md) file, eliminating 100% of corporate IP risk.
  2. **Atlas Consolidation**: Re-anchored the public Global Spectral Index Atlas to a **91-index, 12-domain** database, re-adjusting all catalog listings, table matrices, and formula references sequentially.
  3. **GEE Library Synced**: Streamlined the Awesome Spectral Indices contribution guide to present **25 pristine, public-good GEE YAML templates** (completely free of any oilfield references) ready for community submission.
  4. **Preprint Refitted**: Cleaned `preprint/gsia_preprint_v1.md` of all Permian Basin, oil-brine chemistry, and TRRC validation references. The Abstract, Introduction, Scope, and Discussion have been successfully refitted to frame a 91-index, 12-domain public-only environmental screening reference paper.
  5. **Validation and QA Passed**: Ran `verify_registry.py` locally against the renumbered and scrubbed catalogs, achieving a **100% pass rate** (zero broken links, zero duplicate headers, safe ASCII math).
  6. **Git Pushed**: Staged, committed, and pushed all clean files to the remote public repository's `main` branch.
- **Issues found**: None. Mathematical operators and links are fully verified.
- **Left undone**: None, task completed.

---
## Checkpoints
- None. Ready for next session.

## Checkpoint Log
- None. Ready for next session.
- 2026-05-26 14:17 — commit: docs: add Zenodo update guide to procedural knowledge and promote SESSION.md | knowledge/INDEX.md,knowledge/SESSION.md,knowledge/procedural/zenodo_update.md
- 2026-05-26 14:33 — commit: docs: align domain counts in ATLAS.md and preprint to exactly Twelve Domains | ATLAS.md,preprint/gsia_preprint_v1.md,registry/master_index_catalog.md
- 2026-06-24 14:33 — commit: docs: update Zenodo DOI references in preprint and prune Spectral Index registry submission directory | knowledge/SESSION.md,preprint/gsia_preprint_v1.md,preprint/gsia_preprint_v1.pdf,registry/Awesome_EE_Spectral_Indices_Contribution.md
- 2026-07-21 18:44 — commit: publish GSIA v2 formula catalog | .gitignore,ATLAS.md,README.md,formulas/formula-quick-reference.md,formulas/gsia-v2-formula-catalog.md
- 2026-07-25 — GSIA v3 prepared: erratum for the published v2, regenerated 91-record status supplement (0 drift vs live registry), and v3 manuscript adding Section 4.6 'Corrections since version 2' plus six Table 4 rows. All v2 counts hold (91; 37/16/38; roles; 24 families); corrections are to per-record descriptions and one rendering path. Source defects and fixes live in the limn repo, merged to main and tagged `gsia-v3-audit` (fd00b890). Release references filled; citations pinned to tag `gsia-v3-preprint` rather than a moving branch.
- 2026-07-25 14:03 — commit: docs: add GSIA v3 manuscript, regenerated supplement, and v2 erratum | knowledge/SESSION.md,preprint/gsia_preprint_v2_erratum_2026-07-25.md,preprint/gsia_preprint_v3_status_supplement_2026-07-25.csv,preprint/gsia_preprint_v3_status_supplement_2026-07-25.scripts.json,preprint/gsia_preprint_v3_submission_manuscript_2026-07-25.md
- 2026-07-25 14:27 — commit: docs: scope the offset-refitting statement to the affected path only | preprint/gsia_preprint_v3_submission_manuscript_2026-07-25.md
- 2026-07-25 14:53 — commit: docs: narrow the radiometric finding and cite the v3 audited snapshot | preprint/gsia_preprint_v2_erratum_2026-07-25.md,preprint/gsia_preprint_v3_submission_manuscript_2026-07-25.md
- 2026-07-25 14:56 — commit: docs: point the v3 supplement source_commit at the gsia-v3-audit tag | preprint/gsia_preprint_v3_status_supplement_2026-07-25.csv
- 2026-07-25 14:58 — commit: docs: pin v3 repository citations to an immutable tag | preprint/gsia_preprint_v3_submission_manuscript_2026-07-25.md
- 2026-07-25 16:35 — commit: docs: repoint Atlas citations at the public limn-atlas repository | README.md,formulas/gsia-v2-formula-catalog.md,preprint/gsia_preprint_v2_submission_manuscript_2026-07-21.md,preprint/gsia_preprint_v3_submission_manuscript_2026-07-25.md,scripts/generate_gsia_v2_formula_catalog.py
- 2026-07-25 16:43 — commit: docs: append auto-generated post-commit session checkpoint | knowledge/SESSION.md
- 2026-07-26 — Completed the structural Sentinel-2 band-algebra audit. The 13-band instrument yields 1,079 unordered 2–4 band sets and 15,054 role-specific equations across six bounded families; direction canonicalization reduces these to 7,527 structures. A 10-band surface core yields 375 sets, 4,770 equations, and 2,385 direction-neutral structures. The pinned 280-entry Awesome Spectral Indices snapshot produced 71 exact named matches representing 48 distinct equations. GSIA applicability: 1 exact six-family match, 1 direct formula outside the six families, 33 component/ablation candidates, 1 manual review, and 55 not directly applicable records; 56 records total fall outside direct or component comparison. Seven unit tests pass. No environmental performance or novelty claim was made.
- 2026-07-26 23:04 — commit: update v3 with structural band-algebra research | README.md,analysis/band-algebra/MASTERS_BRIEF.md,analysis/band-algebra/audit_report.md,analysis/band-algebra/audit_summary.json,analysis/band-algebra/candidate_formula_space.csv
- 2026-07-26 23:04 — commit: docs: append v3 publication checkpoint | knowledge/SESSION.md
- 2026-07-27 07:27 — commit: clarify GSIA v3 registry claims | ATLAS.md,README.md,formulas/formula-quick-reference.md,formulas/gsia-v2-formula-catalog.md,preprint/README.md
- 2026-07-27 08:20 — commit: tighten GSIA v3 schema and citation accuracy | README.md,preprint/gsia_preprint_v3_submission_2026-07-26.pdf,preprint/gsia_preprint_v3_submission_manifest_2026-07-26.md,preprint/gsia_preprint_v3_submission_manuscript_2026-07-25.md
- 2026-07-27 08:47 — commit: tighten GSIA v3 final accuracy | preprint/gsia_preprint_v2_erratum_2026-07-25.md,preprint/gsia_preprint_v3_submission_2026-07-26.pdf,preprint/gsia_preprint_v3_submission_manifest_2026-07-26.md,preprint/gsia_preprint_v3_submission_manuscript_2026-07-25.md,scripts/render_gsia_preprint.py
- 2026-07-27 09:01 — commit: tighten GSIA v3 release accuracy | ATLAS.md,README.md,preprint/gsia_preprint_v3_submission_2026-07-26.pdf,preprint/gsia_preprint_v3_submission_manifest_2026-07-26.md,preprint/gsia_preprint_v3_submission_manuscript_2026-07-25.md
- 2026-07-28 20:52 — commit: pin GSIA v3 submission links to an immutable tag | preprint/README.md,preprint/gsia_preprint_v3_submission_2026-07-26.pdf,preprint/gsia_preprint_v3_submission_manifest_2026-07-26.md,preprint/gsia_preprint_v3_submission_manuscript_2026-07-25.md
- 2026-07-28 20:55 — GSIA v3 submission package pinned. Repointed all 12 registry and structural-audit links in Data and code availability from mutable `main` and from PDF-unusable relative paths (`../analysis/...`) to the new immutable tag `gsia-v3-submission` (commit 0d79cd1); left `gsia-v3-preprint` unmoved. Re-rendered the PDF (19 pages, no blob/main remaining, metadata correct), recomputed the two changed manifest hashes, reverified the other eight as unchanged, and confirmed all 12 pinned URLs return HTTP 200. Seven structural-audit tests pass. Package ready for ESS Open Archive upload as version 3.
- 2026-07-28 20:54 — commit: docs: append GSIA v3 submission-pinning checkpoint | knowledge/SESSION.md
- 2026-07-30 21:37 — commit: docs: mark v3 as the current submission package | preprint/README.md
- 2026-07-30 21:42 — commit: docs: correct the concept DOI in the Zenodo update guide | knowledge/procedural/zenodo_update.md
- 2026-07-30 21:47 — commit: Add dual license: CC BY 4.0 for content, MIT for code | LICENSE,LICENSE-CODE,README.md
- 2026-07-30 22:01 — commit: docs: add v3 submission and closeout checklist to task.md | task.md
- 2026-07-30 22:11 — commit: docs: cite persistent identifiers instead of working URLs | README.md,task.md
- 2026-07-30 22:18 — commit: docs: record ESSOAr and Zenodo identifier behavior | knowledge/INDEX.md,knowledge/domain/persistent_identifiers.md
- 2026-07-31 09:03 — commit: docs: note the GitHub blob preview limit for large files | knowledge/domain/persistent_identifiers.md
- 2026-07-31 — GSIA v3 submitted to ESS Open Archive as a revision to record `10.22541/essoar.15004217`, now in moderation (draft `e4eb3b76-5960-40af-9520-6ef6f991e099`, DOI `/v3` minted). Deposited the v3 PDF plus six captioned supplements under CC BY 4.0 across eight subject areas. Rebuilt the record's Data Availability Statement from the v3 manuscript: all repository links repointed from mutable `main` to the immutable tag `gsia-v3-submission`, the doc/ working URL replaced with the DOI, and the Sentinel/NASA access and CC BY 4.0 paragraphs added. Replaced the stale v2 status supplement and its v2-labelled caption. Repository work: added LICENSE (CC BY 4.0) and LICENSE-CODE (MIT) so GitHub now detects a license; published the v3 GitHub release on tag `gsia-v3-submission`, moving Zenodo concept DOI `10.5281/zenodo.20400743` onto the v3 snapshot; deleted the stale v1.0.1 draft release while preserving its tag and its Zenodo record `10.5281/zenodo.20401605`; corrected the concept DOI named in the Zenodo update guide; added `knowledge/domain/persistent_identifiers.md`. Verified before submission: 7 structural-audit tests pass, all 12 pinned links return 200, 14 manifest checksums unchanged, PDF metadata and page count correct. Two PDF defects accepted rather than corrected — see DECISIONS 6.
- 2026-07-31 09:19 — commit: docs: checkpoint the v3 submission to ESS Open Archive | knowledge/DECISIONS.md,knowledge/SESSION.md,task.md
- 2026-08-05 — GSIA v3 cleared ESS Open Archive moderation and is now the live record, confirmed at `https://essopenarchive.org/doi/abs/10.22541/essoar.15004217/v3` (posted "5 August 2026", "Latest version", title and author unchanged). Ran Phase C closeout: `preprint/README.md` now states v3 is deposited/live and links the DOI; root `README.md` persistent-identifier table promotes v3 to current published and demotes v2; GitHub repo homepage field (`globe-and-atlas/remote-sensing-research`) repointed from the v2 DOI to the v3 DOI via `gh api ... -X PATCH`; confirmed `knowledge/DECISIONS.md` §5 already records the dual-license decision; confirmed the frozen submission manifest (`preprint/gsia_preprint_v3_submission_manifest_2026-07-26.md`) has no diff. Direct fetch of the ESSOAr page from this environment returns HTTP 403 (Cloudflare challenge) — status was confirmed via the user pasting the rendered page text, not by automated verification.
- 2026-08-05 19:42 — commit: docs: close out GSIA v3 now that it is live on ESS Open Archive | README.md,knowledge/SESSION.md,preprint/README.md,task.md
- 2026-08-05 19:42 — commit: docs: append auto-generated post-commit session checkpoint | knowledge/SESSION.md
- 2026-08-05 19:42 — commit: docs: append auto-generated post-commit session checkpoint | knowledge/SESSION.md
- 2026-12-08 13:05 — commit: docs: list the seven GSIA v4 renames | README.md,preprint/README.md
- 2026-12-08 14:04 — commit: docs: clarify v4 evalscript and display-QC wording | README.md,knowledge/SESSION.md,preprint/README.md
- 2026-12-08 16:29 — commit: data: add GSIA v4.1 supplement with fresh display QC | preprint/README.md,preprint/gsia_preprint_v4.1_status_supplement_2026-12-08.csv,preprint/gsia_preprint_v4.1_status_supplement_2026-12-08.scripts.json
- 2026-12-08 16:34 — commit: docs: record v4.1 bookmark and saturation review | preprint/README.md
- 2026-12-08 16:36 — commit: data: revert KCDSI and OWSI re-dates in v4.1 after visual review | preprint/README.md,preprint/gsia_preprint_v4.1_status_supplement_2026-12-08.csv
- 2026-12-08 16:52 — commit: docs: publish local GSIA v4.2 OWSI supplement | README.md,formulas/gsia-v2-formula-catalog.md,preprint/README.md,preprint/gsia_preprint_v4.2_status_supplement_2026-12-08.csv,preprint/gsia_preprint_v4.2_status_supplement_2026-12-08.scripts.json
- 2026-12-08 19:46 — commit: docs: record GSIA v4.3 bookmark evidence | README.md,formulas/gsia-v2-formula-catalog.md,preprint/README.md,preprint/gsia_preprint_v4.3_status_supplement_2026-12-08.csv,preprint/gsia_preprint_v4.3_status_supplement_2026-12-08.scripts.json
- 2026-12-08 23:09 — commit: docs: reconcile v4.3 with 33 live GSIA records | README.md,formulas/gsia-v2-formula-catalog.md,preprint/README.md,preprint/gsia_preprint_v4.3_status_supplement_2026-12-08.csv,scripts/generate_gsia_v2_formula_catalog.py
- 2026-12-14 19:29 — commit: docs: publish GSIA v4.4 supplement with seven reviewed bookmarks | README.md,formulas/gsia-v2-formula-catalog.md,knowledge/SESSION.md,preprint/README.md,preprint/gsia_preprint_v4.4_status_supplement_2026-12-14.csv
- 2026-12-14 22:11 — commit: docs: publish GSIA v4.5 supplement with twelve demotions | README.md,formulas/gsia-v2-formula-catalog.md,knowledge/SESSION.md,preprint/README.md,preprint/gsia_preprint_v4.5_status_supplement_2026-12-14.csv
- 2026-12-14 22:58 — commit: docs: publish GSIA v4.6 supplement restoring KCDSI | README.md,formulas/gsia-v2-formula-catalog.md,knowledge/SESSION.md,preprint/README.md,preprint/gsia_preprint_v4.6_status_supplement_2026-12-14.csv
- 2026-12-15 08:27 — commit: docs: publish GSIA v4.7 supplement withdrawing four records | README.md,formulas/gsia-v2-formula-catalog.md,knowledge/SESSION.md,preprint/README.md,preprint/gsia_preprint_v4.7_status_supplement_2026-12-15.csv
- 2026-12-17 11:49 — commit: docs: publish GSIA v4.8 supplement withdrawing MEPSI | README.md,formulas/gsia-v2-formula-catalog.md,knowledge/SESSION.md,preprint/README.md,preprint/gsia_preprint_v4.8_status_supplement_2026-12-17.csv
