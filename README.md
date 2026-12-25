# Frontal theta and beta oscillations during lower-limb movement in Parkinson’s disease: raw pedaling EEG

Private-first BIDS raw EEG conversion of the upstream BrainVision release mirrored at https://huggingface.co/datasets/jalauer/Singh2020 (pinned revision 7a78668238998fadcb6520d3ceda1e60dbaf7fd1). It contains all 39 upstream BrainVision recordings, one for each of 39 group-prefixed participant codes (`sub-control*`, `sub-pd*`), totalling 3.320767 hours measured from the headers.

## Source

- Dataset mirror: https://huggingface.co/datasets/jalauer/Singh2020/tree/7a78668238998fadcb6520d3ceda1e60dbaf7fd1
- Official study index: https://narayanan.lab.uiowa.edu/datasets
- Study paper: https://doi.org/10.1016/j.clinph.2019.12.399

The mirror card states the licence as PDDL v1.0 and names the source authors. The conversion is pinned to the revision above; `dataset_description.json` records the same URL and version.

## Task

Task `pedaling` is the documented lower-limb task: a black warning cue precedes a green GO cue that instructs one pedal rotation. Marker codes 1 and 2 are represented as `warning cue` and `GO cue`; other codes retain their upstream text.

## Conversion notes

The `.eeg` signal files are byte-identical to the pinned release and all 39 have distinct SHA-256 checksums. BrainVision file references were updated for BIDS names. `New Segment` acquisition timestamps were replaced with `19000101000000000000`; marker positions, types, and descriptions are unchanged. Non-recording demographics, processed MATLAB data, scripts, documents, and tables were omitted. No participant crosswalk or demographics were added.

## Authors

Arun Singh, Rachel C. Cole, Arturo I. Espinoza, Darin Brown, James F. Cavanagh, Nandakumar S. Narayanan.

## Ethics

No ethics approval statement was verified for this conversion. The study paper's ethics sentence could not be retrieved and checked verbatim during conversion, so no `EthicsApprovals` entry is provided. Ethics status for the original study should be confirmed against the paper before release.
