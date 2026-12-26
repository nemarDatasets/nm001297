# DECOMEG: Brain Activity During Typing (MEG & EEG)

This conversion contains raw MEG and EEG recordings of Spanish sentence typing and finger tapping at the Basque Center on Cognition, Brain and Language (BCBL). The recording groups extend beyond the analysis cohort. Do not interpret the 38 labels as a verified count of distinct people.

## Source

[SpanishBCBL](https://huggingface.co/datasets/bcbl190626/SpanishBCBL), revision [88f9096c6ce3a3fb17cc7b8e3131ff7f96da5684](https://huggingface.co/datasets/bcbl190626/SpanishBCBL/tree/88f9096c6ce3a3fb17cc7b8e3131ff7f96da5684). The source card releases the data under CC BY-NC 4.0 (see LICENSE). It cites [Lévy et al.](https://doi.org/10.1038/s41593-026-02303-2) and [Zhang et al.](https://arxiv.org/abs/2502.07429).

## Scope and participants

The source card lists 231 FIF files and 117 BrainVision triplets. The conversion comprises 143 MEG runs stored in 201 FIF parts after re-saving and splitting, plus all 117 EEG runs. The conversion excluded duplicate MEG directories, empty-room and test data. The source's 84 MEG and 62 EEG MATLAB behavioral logs are omitted.

Zhang et al. describe 35 volunteers, 20 per modality with five in both. One MEG participant was excluded from analysis. The source card reports 19 MEG participants after merging repeated sessions and applying exclusions. This broader recording inventory has 21 MEG groups and 22 EEG groups with five shared labels. It retains runs outside the analysis selection. The correspondence of the additional groups to distinct people remains unresolved. Restrict participant-level analyses until the source authors confirm the grouping.

## Tasks and files

- `task-typing` denotes sentence blocks. Participants read a sentence word by word, waited for a cue and typed from memory without visual feedback.
- `task-tapping` denotes the finger-tapping localizer. Session labels identify the modality and session sequence. Run numbers distinguish blocks within each task and session.
- Event tables give recording triggers where available. They do not reconstruct word or sentence timing from the omitted logs.

The source describes both systems at 1,000 Hz. The FIF headers distinguish 119 MEG runs at 2,048 Hz and 24 at 1,000 Hz. Each has 102 magnetometers and 204 planar gradiometers. The EEG files are sampled at 1,000 Hz. The channel tables describe 114 runs with 61 EEG and three ocular channels and three runs with 64 EEG channels and one miscellaneous channel. The EEG reference is unspecified in the headers. The paper's offline filtering and downsampling for analysis were not applied here.

## Ethics

Zhang et al., Methods, Participants (https://arxiv.org/abs/2502.07429) state “The study was approved by the local ethics committee.” The dataset card states “Recordings are from consenting healthy adult volunteers under the study's approved ethics protocol at BCBL.”

## Privacy and quality control

The conversion removes the source identifiers from participant metadata, strips BrainVision segment timestamps and impedance clock times, and replaces local split-file paths with relative references. The FIF files use anonymized time values. The NeuralReport in `derivatives/neuralreport/` covers the 117 EEG runs only. Its 27.69 hours describe the EEG subset.

## Summary of recordings and channels

Across 38 subject labels and 89 sessions, the dataset contains 260 recordings (143 MEG runs and 117 EEG runs).

- **Sampling rates:** 1000 Hz (117 EEG runs and 24 MEG runs) and 2048 Hz (119 MEG runs).
- **Channel counts and auxiliary types:** MEG runs contain 312 channels (102 magnetometers, 204 planar gradiometers, plus auxiliary channels including `ECG`). EEG runs contain 64–65 channels including `EOG` (three ocular channels in 114 runs; one miscellaneous channel in three runs).

## Directory layout

```text
dataset_description.json       Dataset metadata and provenance
README.md                      This documentation
CHANGES                        Version history
LICENSE                        CC-BY-NC-4.0 license text
participants.tsv/json          Subject inventory and column definitions
derivatives/neuralreport/      QC report
sub-*/ses-*/
  *_scans.tsv                  Scan inventory
  meg/                         FIF recordings, sidecars, channels, events, coordsystem
  eeg/                         BrainVision recordings, sidecars, channels, events
```
