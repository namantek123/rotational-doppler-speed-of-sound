# Rotational Doppler Effect — Speed of Sound Measurement

Experimental physics investigation measuring the speed of sound in air using the rotational Doppler effect, completed as part of the Introduction to Laboratory Skills (31ILS) course at Eindhoven University of Technology (TU/e).

## Repository Structure

```text
.
├── data/
│   ├── Doppler_Effect_Run1_2026-10-10.xlsx
│   ├── Doppler_Effect_Run2_2026-10-10.xlsx
│   ├── Gyroscope_Run1_2026-10-10.xlsx
│   └── Gyroscope_Run2_2026-10-10.xlsx
├── analysis/
│   └── rotational_doppler_analysis.opju
├── docs/
│   ├── lab_journal.pdf
│   ├── lab_journal_overview.png
│   └── presentation.pptx
└── README.md
```

## Overview

- **Objective:** Determine the speed of sound by relating the measured acoustic Doppler frequency shift of a rotating source to its angular velocity.
- **Data Acquisition:** Acoustic frequency shift and angular velocity time-series recorded across two experimental runs using mobile/sensor instrumentation (exported as `.xlsx`).
- **Analysis:** Data fitting, plotting, and uncertainty propagation performed in **OriginPro** (`.opju`).
- **Documentation:** Full experimental procedure, raw-to-processed workflow, and findings are documented in `docs/lab_journal.pdf` and summarized in `docs/presentation.pptx`.

## Reproducing the Analysis

1. Open `analysis/rotational_doppler_analysis.opju` in OriginPro (2026 or newer).
2. Raw input workbooks are stored in `data/` with matching run timestamps.
