# Singh2020: EEG Parkinson's Classification Dataset with Pedaling Task

This raw BIDS dataset contains continuous BrainVision EEG and ankle accelerometry from a lower-limb pedaling study. The 39 recordings span 3.320767 hours, one recording per participant. The study included 26 people with Parkinson’s disease and 13 controls.

## Source

The conversion uses all 39 BrainVision triplets in `raw_data/` at [jalauer/Singh2020](https://huggingface.co/datasets/jalauer/Singh2020/tree/7a78668238998fadcb6520d3ceda1e60dbaf7fd1), revision `7a78668238998fadcb6520d3ceda1e60dbaf7fd1`. All 39 signal files have distinct SHA-256 checksums matching the pinned release. The conversion excludes the processed MATLAB files, the modeling table with participant information, scripts and study documents.

## Redistribution rights

The [study paper](https://doi.org/10.1016/j.clinph.2019.12.399) identifies two sources in its acknowledgments.

> All data and code for this study will be available on-line at narayanan.lab.uiowa.edu or PREDiCT.

Both sources link to the same **PD Gait** folder in study coauthor James F. Cavanagh’s University of New Mexico OneDrive. The [Iowa lab](https://narayanan.lab.uiowa.edu/datasets) links it under the paper title as [Code/Dataset](https://bit.ly/3aTu766). The [University of New Mexico PRED+CT registry](https://predict.cs.unm.edu/downloads.php) links it as [the d011 download](https://bit.ly/32dsmMS). The [project FAQ](https://predict.cs.unm.edu/help.php) names Cavanagh as a project lead.

Registry entry **d011, PD Gait** names Arun Singh and Kumar Narayanan, links the same paper and describes BrainVision recordings of the lower-limb pedaling task in 26 patients and 13 controls. The PDDL terms below come from that registry. The Hugging Face uploader disclaims ownership of the data.

The registry gives the following notice under “Additional Information” (original spelling).

> This database and its contents are made available under the Public Domian Dedication and License v1.0.

The notice links to the [Open Data Commons PDDL 1.0](https://opendatacommons.org/licenses/pddl/1.0/). This is the PDDL-1.0 dedication documented in the mirror and in `LICENSE`.

## File layout

Each participant has a single `sub-*/eeg/` directory. The BrainVision header (`.vhdr`) points to the signal (`.eeg`) and markers (`.vmrk`). The EEG JSON sidecar describes acquisition. The channels and events tables list the signal columns and marker timing, respectively. The root `participants.tsv` contains only participant labels.

## Task and signals

In `task-pedaling`, a small black circle warned participants to prepare. A green circle prompted one pedal rotation. The event tables contain 2,128 warning cues (code 1), 2,120 GO cues (code 2) and five additional segment boundaries. The first segment marker in each recording remains in the marker file. Event durations describe the one-sample markers. The paper reports a 0.5-second display for the warning cue.

The study used a 64-channel cap with a Brain Products actiCHamp amplifier, Pz as online reference and FPz as ground. Each recording has 66 channels in total, comprising 63 EEG channels and three left-ankle accelerometer axes (X, Y and Z, classified as MISC). The accelerometer unit label `C` comes from the BrainVision headers. Acquisition and stored sampling rates are both 500 Hz. The analysis steps described in the paper, including epoching and average referencing, apply to the processed data excluded here.

The original BrainVision headers list DC to 140 Hz with the notch filter off for all 66 channels. The software filter table lists a 10 s low-cutoff time constant for the 63 EEG channels and no filter for the accelerometer. The paper reports a 0.1 Hz high-pass filter. As the headers give the software setting in seconds, the EEG `low_cutoff` field in hertz is marked `n/a`. The sidecars preserve the original time constant.

BrainVision file references use BIDS filenames. All 44 New Segment timestamps use the placeholder `19000101000000000000`. The quality report is in `derivatives/neuralreport/report.html`.

## Ethics

Section 2.1 of [Singh et al. (2020)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8112379/) reports approval and consent in separate sentences.

> All protocols were approved by the University of Iowa Office of the Institutional Review Board (IRB).

> All subjects provided written informed consent.
