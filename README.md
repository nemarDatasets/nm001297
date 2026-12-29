[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001297-blue)](https://doi.org/10.82901/nemar.nm001297)

# DECOMEG: Brain Activity During Typing (MEG & EEG)

This conversion contains raw MEG and EEG recordings of Spanish sentence typing and finger tapping at the Basque Center on Cognition, Brain and Language (BCBL). The recording groups extend beyond the analysis cohort. Do not interpret the 38 labels as a verified count of distinct people.

## Source

[SpanishBCBL](https://huggingface.co/datasets/bcbl190626/SpanishBCBL), revision [88f9096c6ce3a3fb17cc7b8e3131ff7f96da5684](https://huggingface.co/datasets/bcbl190626/SpanishBCBL/tree/88f9096c6ce3a3fb17cc7b8e3131ff7f96da5684). The source card releases the data under CC BY-NC 4.0 (see LICENSE). It cites [Lévy et al.](https://doi.org/10.1038/s41593-026-02303-2) and [Zhang et al.](https://arxiv.org/abs/2502.07429).

## Scope and participants

The source card lists 231 FIF files and 117 BrainVision triplets. The conversion comprises 143 MEG runs stored in 201 FIF parts after re-saving and splitting, plus all 117 EEG runs. The conversion excluded duplicate MEG directories, empty-room and test data. The source's 84 MEG and 62 EEG MATLAB behavioral logs are omitted.

Zhang et al. describe 35 volunteers, 20 per modality with five in both. One MEG participant was excluded from analysis. The source card reports 19 MEG participants after merging repeated sessions and applying exclusions. This recording inventory has 21 MEG groups and 22 EEG groups with five shared labels. It retains runs outside the analysis selection. The authors’ [Brain2Qwerty loader](https://github.com/facebookresearch/brain2qwerty/blob/5f9889621d0df391c5aab37c996683d308e6e926/studies/spanishbcbl.py) skips a left-handed MEG group and filters EEG files for naming issues, interrupted sessions and missing or mismatched logs. It also skips tapping for the typing analysis.

The source card now states which of its MEG labels belong to the same person: `S1` and `S18`; `S4` and `S14`; `S5`, `S10` and `S21`. In this copy the recordings of these seven source labels are already joined under three labels, `sub-06`, `sub-09` and `sub-10`; this was checked by comparing the file sizes of every session with the source. No further merging of MEG labels is needed. The 21 MEG labels here fit the 19 participants of the card once the participant whom the card excludes and the left-handed group that the loader skips are left out. The card makes no such statement about the EEG labels, so the number of distinct people among them is not confirmed.

## Tasks and files

- `task-typing` denotes sentence blocks. Participants read a sentence word by word, waited for a cue and typed from memory. A square rotated with each keypress, but the typed characters were hidden.
- `task-tapping` denotes the finger-tapping localizer. Session labels identify the modality and session sequence. Run numbers distinguish blocks within each task and session.
- Event tables give recording triggers where available. They do not reconstruct word or sentence timing from the omitted logs.

## Recordings and channels

The 89 sessions contain 260 recordings totaling 57.34 hours by the recording sidecars. MEG accounts for 106 typing and 37 tapping runs. EEG accounts for 88 typing and 29 tapping runs. Split FIF parts count as one run.

The source card describes both systems at 1000 Hz. The table reports the sampling frequencies and channel counts in this conversion. The source does not explain the difference for the 119 MEG runs at 2048 Hz. The paper’s offline filtering and downsampling to 50 Hz were analysis steps.

| System | Runs | Sampling rate | Total channels | Channel composition |
|---|---:|---:|---:|---|
| MEGIN Elekta Neuromag | 119 | 2048 Hz | 312 | 306 MEG, 2 EOG, 1 ECG, 3 triggers |
| MEGIN Elekta Neuromag | 14 | 1000 Hz | 322 | 306 MEG, 2 EOG, 1 ECG, 1 trigger, 11 system clocks, 1 miscellaneous |
| MEGIN Elekta Neuromag | 10 | 1000 Hz | 309 | 306 MEG, 3 triggers |
| Brain Products EEG | 114 | 1000 Hz | 64 | 61 EEG, 3 EOG |
| Brain Products EEG | 3 | 1000 Hz | 65 | 64 EEG, 1 miscellaneous |

Each MEG run has 102 magnetometers and 204 planar gradiometers. The sidecars count the 11 system clocks among the 12 miscellaneous channels where present. The EEG reference is unspecified in the headers.

## Ethics

Lévy et al. (Nature Neuroscience, https://doi.org/10.1038/s41593-026-02303-2), Methods, Participants, state: “Participants gave their informed consent and were compensated 12 euros per hour for their participation.” and “This study was approved by the local ethics committee.” The paper does not name the committee or give a protocol number. Zhang et al. (https://arxiv.org/abs/2502.07429) use the same sentence. The dataset card states “Recordings are from consenting healthy adult volunteers under the study's approved ethics protocol at BCBL.” We have not confirmed the committee name or protocol number with the source authors.

## Privacy and quality control

The conversion removes the source identifiers from participant metadata, strips BrainVision segment timestamps and impedance clock times, and replaces local split-file paths with relative references. The FIF files use anonymized time values. The NeuralReport in `derivatives/neuralreport/` covers the 117 EEG runs only. Its 27.69 hours describe the EEG subset.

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

## Channel QC

### EEG `Audio` channel inspection
All 3 occurrences of the `Audio` channel (`MISC`, `sfreq=1000.0 Hz`, Nyquist `500 Hz`) appear in `sub-26_ses-eeg02` and were inspected across their entire recording duration:
- `sub-26_ses-eeg02_task-tapping_run-01`: `dur=476.6s`, `min=-44.71`, `max=-18.46`, `std=1.938`, `rms=31.91`, `frac_nonzero=1.000`, `voice_band_frac(80-499Hz)=0.1760`
- `sub-26_ses-eeg02_task-typing_run-01`: `dur=1091.2s`, `min=-41.35`, `max=-25.64`, `std=1.929`, `rms=31.98`, `frac_nonzero=1.000`, `voice_band_frac(80-499Hz)=0.1716`
- `sub-26_ses-eeg02_task-typing_run-02`: `dur=1368.3s`, `min=-42.42`, `max=-26.71`, `std=1.927`, `rms=32.07`, `frac_nonzero=1.000`, `voice_band_frac(80-499Hz)=0.1712`

All three show a constant DC offset around `-32` with stationary low-amplitude variance (`std=1.93`) and no speech/audio bursts. The BrainVision headers set a high cutoff of 100 Hz for this channel, which leaves hardly any intelligible speech. This check is statistical only: no one listened to the channel, and only part of each recording was examined in earlier checks. The channel is kept as recorded; it is not a verified microphone and not a verified stimulus.

### MEG channels without signal
The 143 MEG channel tables (44,726 rows for the 201 FIF files) mark 1,195 entries as `bad` in 131 tables: 829 magnetometers and 366 planar gradiometers.

- 1,075 of them were marked up to version 1.0.3. The last of these checks used 60 s in the middle of each recording and a limit of 1e-4 of the median standard deviation of the MEG channels.
- 120 more, in 25 tables, were added in version 1.0.4. For 119 of them the standard deviation is below 1% of the median of their sensor type in at least half of the stretches checked (five stretches of 8 s, spread over each FIF file); twelve are constant. One magnetometer of `sub-03_ses-meg02_task-typing_run-01` changes between no signal and more than 50 times the median.
- In the same recording, 35 other magnetometers have no signal in the first stretch only. They stay `good`; check the start of the recording before use.
