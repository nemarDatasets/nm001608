[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001608-blue)](https://doi.org/10.82901/nemar.nm001608)

# Singh2020: EEG Parkinson's Classification Dataset with Pedaling Task

This raw BIDS dataset contains continuous BrainVision EEG and ankle accelerometry from a lower-limb pedaling study. The 39 recordings span 3.320767 hours, one recording per participant. The study included 26 people with Parkinson’s disease and 13 controls.

## Source

The conversion uses all 39 BrainVision triplets in `raw_data/` at [jalauer/Singh2020](https://huggingface.co/datasets/jalauer/Singh2020/tree/7a78668238998fadcb6520d3ceda1e60dbaf7fd1), revision `7a78668238998fadcb6520d3ceda1e60dbaf7fd1`. All 39 signal files have distinct SHA-256 checksums matching the pinned release. The conversion excludes the processed MATLAB files, the modeling table with participant information, scripts and study documents.

## Redistribution rights

The [University of New Mexico PRED+CT downloads page](https://predict.cs.unm.edu/downloads.php) lists **d011, PD Gait** and gives the following terms under “Additional Information” on that same page (original spelling).

> This database and its contents are made available under the Public Domian Dedication and License v1.0.

The notice links to [Open Data Commons PDDL 1.0](https://opendatacommons.org/licenses/pddl/1.0/). It covers the registry and its contents. The [project FAQ](https://predict.cs.unm.edu/help.php) identifies study coauthor James F. Cavanagh as one of the two project leads and states “All downloads are fully open source without registration.”

The d011 row names Arun Singh and Kumar Narayanan, cites grant NINDS R01100849 and links to the [study article](https://www.sciencedirect.com/science/article/pii/S1388245720300092). It describes a BrainVision lower-limb pedaling task with 26 patients and 13 controls. The [paper’s acknowledgments](https://doi.org/10.1016/j.clinph.2019.12.399) cite the same grant and identify both distribution sites.

> All data and code for this study will be available on-line at narayanan.lab.uiowa.edu or PREDiCT.

The [Iowa lab’s dataset list](https://narayanan.lab.uiowa.edu/datasets) links the paper to [Code/Dataset](https://bit.ly/3aTu766). That link and the [d011 download](https://bit.ly/32dsmMS) point to the same PD Gait folder in Cavanagh’s University of New Mexico OneDrive. The file checksums above refer to the pinned [Hugging Face mirror](https://huggingface.co/datasets/jalauer/Singh2020/blob/7a78668238998fadcb6520d3ceda1e60dbaf7fd1/README.md). Its uploader disclaims ownership and attributes PDDL 1.0 to the original authors. The full PDDL-1.0 text is in `LICENSE`.

## File layout

Each participant has a single `sub-*/eeg/` directory. The BrainVision header (`.vhdr`) points to the signal (`.eeg`) and markers (`.vmrk`). The EEG JSON sidecar describes acquisition. The channels and events tables list the signal columns and marker timing, respectively. The root `participants.tsv` contains only participant labels.

## Task and signals

In `task-pedaling`, a small black circle warned participants to prepare. A green circle prompted one pedal rotation. The event tables contain 2,128 warning cues (code 1), 2,120 GO cues (code 2) and five additional segment boundaries. The first segment marker in each recording remains in the marker file. Event durations describe the one-sample markers. The paper reports a 0.5-second display for the warning cue.

The study used a 64-channel cap with a Brain Products actiCHamp amplifier, Pz as online reference and FPz as ground. Each recording has 66 channels in total, comprising 63 EEG channels and three left-ankle accelerometer axes (X, Y and Z, classified as MISC). The accelerometer unit label `C` comes from the BrainVision headers. Acquisition and stored sampling rates are both 500 Hz. The analysis steps described in the paper, including epoching and average referencing, apply to the processed data excluded here.

The original BrainVision headers list DC to 140 Hz with the notch filter off for all 66 channels. The software filter table lists a 10 s low-cutoff time constant for the 63 EEG channels and no filter for the accelerometer. The paper reports a 0.1 Hz high-pass filter. As the headers give the software setting in seconds, the EEG `low_cutoff` field in hertz is marked `n/a`. The sidecars preserve the original time constant.

The header and marker files refer to the BIDS signal filenames. The electrode layout comment retains the layout filename without the acquisition computer’s directory path. All 44 New Segment timestamps use the placeholder `19000101000000000000`. The quality report is in `derivatives/neuralreport/report.html`.

## Ethics

Section 2.1 of [Singh et al. (2020)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8112379/) reports approval and consent in separate sentences.

> All protocols were approved by the University of Iowa Office of the Institutional Review Board (IRB).

> All subjects provided written informed consent.
