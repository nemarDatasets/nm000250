# sourcedata — original distribution

Unmodified original files for this dataset as distributed upstream, retrieved via MOABB.
Included so the deposit carries its own provenance instead of depending on an external
URL remaining reachable.

| | |
|---|---|
| MOABB class | `moabb.datasets.Dreyer2023` (moabb 1.5.0) |
| Retrieved | 2026-08-11 |
| Files | 520 |
| Total size | 7502.5 MB |
| License | CC-BY-4.0 |
| Upstream DOI | 10.1038/s41597-023-02445-z |

File **contents** are byte-for-byte as retrieved; no conversion was applied. Filenames are the upstream names: MOABB's local cache stores each download as `<name>/<md5>-<name>`, and that cache-only hash prefix and wrapper directory were removed.
Per-file SHA-256 checksums are in `sourcedata_provenance.json`.

`performance.csv` (the demographic/personality/performance table `moabb.datasets.Dreyer2023.get_subject_info()` reads) was added 2026-10-06 from the same upstream OSF project (`_metainfo_link`); it is dataset-scoped (one file for all subjects), not per-subject.

`sub-13/eeg/sub-13_task-R6online_eeg.edf` (upstream `A13_R6_onlineT.gdf`) was removed on 2026-12-19 (v1.0.6): it contains the EEG of participant 14's third run under a different label sequence (see the top-level README). `sub-14/eeg/sub-14_task-R3online_eeg.edf` and all other files are unchanged. The pre-removal `sub-13_ses-0_scans.tsv` from v1.0.5 is preserved at `sourcedata/scans-1.0.5/sub-13/ses-0/sub-13_ses-0_scans.tsv`.
