[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001497-blue)](https://doi.org/10.82901/nemar.nm001497)

# Data from Human lateral occipital complex is invariant for position and size transformations at the single-neuron level

## Overview
Intracranial human recording dataset for one participant (`sub-01`) recorded with two Utah microelectrode arrays (`acq-A1lfp`, `acq-A2lfp`, and `acq-A2raw`, corresponding to arrays A1 and A2), comprising 11 BrainVision iEEG recordings (8 LFP recordings at 1000.0 Hz and 3 broadband recordings at 30000.0 Hz).

- **Subjects:** 1 (`sub-01`)
- **Sessions:** 0 session directories (`sub-01/ieeg/` stored directly under `sub-01/`)
- **Recordings:** 11 BrainVision iEEG recordings (`sub-01_task-position_acq-A1lfp`, `sub-01_task-position_acq-A2lfp_run-01`..`run-02`, `sub-01_task-position_acq-A2raw_run-01`..`run-02`, `sub-01_task-rf_acq-A1lfp_run-01`..`run-02`, `sub-01_task-rf_acq-A2lfp_run-01`..`run-02`, `sub-01_task-size_acq-A2lfp`, and `sub-01_task-size_acq-A2raw`)
- **Channel counts:** 99 channels in every recording (96 `SEEG` microelectrode channels + 3 `ADC` channels)
- **Sampling rates (Hz):** `1000.0` Hz (8 `acq-A1lfp` and `acq-A2lfp` recordings) and `30000.0` Hz (3 `acq-A2raw` recordings)
- **Total recording duration:** 2.0847 hours (7504.9528 s across all 11 recordings)

## Directory layout
- `dataset_description.json`, `LICENSE`, `README.md`, `CHANGES`: dataset metadata, official `CC-BY-4.0` license text, documentation, and changelog
- `participants.tsv`, `participants.json`, `scans.json`: participant table (`sub-01`, `group=patient`, redacted `age`/`sex`) and scan column descriptions
- `sub-01/sub-01_scans.tsv`: scan inventory listing all 11 BrainVision recordings (`acq_time=n/a`)
- `sub-01/ieeg/`: 11 BrainVision triplets (`.vhdr`, `.vmrk`, `.eeg`), 11 `*_channels.tsv` sidecars, 11 `*_ieeg.json` sidecars, 2 `*_electrodes.tsv` files, and 2 `*_coordsystem.json` files (0 `*_events.tsv` files and no `derivatives/` directory are included in this release)

## Source & Known Issues
- **Upstream sources:** Figshare records `10.6084/m9.figshare.30311629.v1` and `10.6084/m9.figshare.30337921.v1`, associated with Vanhoyland et al. (2026), *Scientific Reports*, `doi:10.1038/s41598-026-43946-2`.
- **Conversion & omitted upstream files:** Eleven upstream Blackrock `.ns2` (1000.0 Hz) and `.ns6` (30000.0 Hz) files were losslessly converted to BrainVision `INT_16` format. Non-BIDS auxiliary files from the upstream archives (`.nev`, `.nex5`, `.mat`, `ReadMe`), stimulus/event tables (`0` `*_events.tsv`), and `derivatives/` reports are not included in this BIDS dataset.
- **Redactions & naming alignment:** Acquisition timestamps in `sub-01/sub-01_scans.tsv` and `age`/`sex` in `participants.tsv` are redacted (`n/a`), and `participants.tsv` `group` is set to `patient` to reflect only what the Figshare source records publish. Both `acq-A1lfp` and `acq-A2*` recordings are stored under `sub-01` because both arrays were implanted in the same patient (Vanhoyland et al., 2026); the eight `acq-A2*` `.vhdr` headers previously retained `sub-02_` `DataFile`/`MarkerFile` strings until corrected to `sub-01_` in `1.0.6` (matching the `.vmrk` headers).

## Ethics
Ethical approval for semi-chronic microelectrode recordings using the Utah array in patients undergoing invasive epilepsy monitoring was granted by the local ethical committee (Ethische Commissie Onderzoek UZ/KU Leuven), study number `s53126`, and written informed consent was obtained prior to participation (Vanhoyland et al., 2026, `doi:10.1038/s41598-026-43946-2`).
