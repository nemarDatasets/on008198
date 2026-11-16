# Reproducibility set — Auditory N1/MMN during treadmill walking

Subject-averaged ERP arrays and derived kinematic tables that deterministically
reproduce every statistic reported in the manuscript.

## Files
- `erp_arrays_n22.mat` — subject- and condition-averaged 32-channel ERP arrays.
  Variables: `dev_array`, `std_array`, `diff_array` (time × channel × condition ×
  subject), plus `times_ms`, `ch_names`, `conditions`, `subjects`, `fs`.
  All reported EEG statistics (Tables 2, 3A, 4) are computed from these arrays.
- `kinematic_wrist_3cond_paired_wide_n22.csv` — per-participant wrist 3D jerk-RMS
  across the three walking conditions.
- `kinematic_L3_3cond_paired_wide_n22.csv` — per-participant L3 (trunk) 3D jerk-RMS
  and vertical/lateral excursion.
- `kinematic_per_subject_long_n22.csv` — the same kinematic outcomes in long format.
- `per_subject_trial_counts_n22.csv` — retained trial counts per participant ×
  condition (Table 1B).

## Reproduce
Analysis code (MATLAB): https://github.com/KurayamaT/walking-eeg-n1-mmn
The raw EEG and the raw wrist/L3 accelerometry are in this dataset
(`sourcedata/kinematic/`).

The raw→arrays step uses FastICA, which is not bit-identical across platforms;
these subject-averaged arrays are the canonical anchor from which all reported
numbers reproduce deterministically.
