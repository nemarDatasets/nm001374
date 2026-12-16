[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001374-blue)](https://doi.org/10.82901/nemar.nm001374)

# Event-based Auditory Attention Decoding Dataset Aarhus University

## What this dataset is

Scalp and in-ear EEG BIDS dataset (`DatasetType: "raw"`) recorded at the Center for Ear-EEG, Department of Electrical and Computer Engineering, Aarhus University, for event-based auditory attention decoding (EventAAD). This deposit contains 120 BrainVision EEG recordings (`.vhdr`/`.vmrk`/`.eeg`, IEEE float32, `30.63 h` total measured from recording headers) converted from 120 upstream EEGLAB `.set` files across 24 participants (5 recordings per participant: 4 auditory attention experimental paradigms of increasing natural-speech complexity plus 1 inter-paradigm spontaneous EEG recording).

## Source and upstream citation

- Upstream dataset title: `Event-based Auditory Attention Decoding Dataset Aarhus University`
- Pinned source release: Nguyen, Nhan Duc Thanh; Mikkelsen, Kaare; Kidmose, Preben (2025). Zenodo, version `1.0.0` (published `2025-08-29`), https://doi.org/10.5281/zenodo.8082867 (`https://zenodo.org/records/8082867`).
- Registered licence: `CC-BY-4.0` (Creative Commons Attribution 4.0 International; covers the converted BIDS recordings and `derivatives/neuralreport/`). Although the earlier January 2025 journal article noted that data analysis was still ongoing at press time, the authors subsequently completed their follow-up study and publicly released version `1.0.0` of the full 24-participant dataset on Zenodo (`2025-08-29`) under `CC-BY-4.0`.
- Associated publications:
  - Nguyen, N. D. T., Mikkelsen, K., & Kidmose, P. (2025). Cognitive component of auditory attention to natural speech events. *Frontiers in Human Neuroscience*, 18, 1460139. https://doi.org/10.3389/fnhum.2024.1460139
  - Nguyen, N. D. T., Mikkelsen, K., & Kidmose, P. (2025). AADNet: End-to-end deep learning for auditory attention decoding. *IEEE Transactions on Neural Systems and Rehabilitation Engineering*. https://doi.org/10.1109/TNSRE.2025.3587637

## Participants, BIDS task/run -> upstream paradigm key, hardware, and upstream processing

- Participants: 24 (`sub-001` to `sub-012` and `sub-014` to `sub-025`, matching both the 24 participants in upstream `participants.tsv` and the 24 participants reported in `10.3389/fnhum.2024.1460139`). `participants.tsv` in this deposit retains subject labels only.
- BIDS task/run labels -> upstream paradigm key (5 recordings per participant = 120 recordings total):
  1. `task-multit` (24 recordings): upstream Paradigm 1 (`multiT~spoken~count`; 16 multi-talker spoken-word target-counting trials per participant).
  2. `task-discrete` (24 recordings): upstream Paradigm 2 (`discrete~discrete~count`; 20 discrete competing-stream word-counting trials per participant).
  3. `task-speech_run-2` (24 recordings): upstream Paradigm 3 (`speech~speech~focus`; 20 competing story-snippet trials WITH predefined target word categories `1`/`2`/`4`/`5`/`6`).
  4. `task-speech` [no `run` entity] (24 recordings): upstream Paradigm 4 (`speech~speech~attend`; 40 competing single-speaker narrative trials WITHOUT predefined target words).
  5. `task-spontaneous` (24 recordings): inter-paradigm spontaneous EEG recorded between experimental paradigms (`spontaneous`, `"recorded between different paradigms for further analyses"`, not one of the four speech/word paradigms).
- Event marker dictionary (`*_events.tsv` `trial_type` & `*_events.json`, from upstream `event_description.json`):
  - `Comment/-1`: `invalid` (or non-target normal spoken word in speech paradigms; code `-1`)
  - `Comment/0`: `non-target` stimulus/word (code `0`)
  - `Comment/1`: `human_name` word class (code `1`, speech paradigms)
  - `Comment/2`: `animal_name` word class (code `2`)
  - `Comment/4`: `number` word class (code `4`, speech paradigms)
  - `Comment/5`: `color` word class (code `5`)
  - `Comment/6`: `plant` word class (code `6`, speech paradigms)
  - `Comment/7`: `spoken word` event (code `7`, `speech~speech~attend`)
  - `Comment/8`: `trial start` (code `8`)
  - `Comment/9`: `trial end` (code `9`)
- Acquisition hardware and channels: Recorded at `1000 Hz` using two **TMSi Mobita** amplifiers (one for 32 Ag/AgCl scalp electrodes and one for 12 IrO2 in-ear ear-EEG electrodes `ELA`-`ELT` and `ERA`-`ERT`, sharing a combined `Fpz` electrode). Each recording contains 46 channels (`uV`): 45 `EEG` channels (32 scalp + 12 ear-EEG + `cRef` common reference channel) and 1 `EOG` channel.
- Upstream processing vs. conversion: As described in `10.3389/fnhum.2024.1460139`, the upstream authors offline re-referenced each amplifier stream to its common reference electrode, segmented trial blocks, and concatenated trial blocks before releasing the BIDS EEGLAB `.set` files. During NEMAR BIDS conversion, all 120 EEGLAB `.set` recordings were rewritten to IEEE float32 BrainVision (`.vhdr`/`.vmrk`/`.eeg`) via MNE-Python and `pybv` (maximum relative float32 sample difference `6.0e-08`), preserving all `248,280` embedded `.set` event markers without additional filtering or resampling.

## What was omitted

The 24 upstream `sub-*.zip` archive wrappers, `stimuli.zip` (audio stimuli), `sample_code.zip` (analysis code), `eventaad_chan32.locs`, native EEGLAB `.set`/`.fdt` containers, and the extended trial/word-level metadata columns in the upstream `*_events.tsv`/`*_events.json` sidecars (`attended_spk`, `attended_stimulus`, `attended_event`, `stimuli_idx`, `epoch`, `word`) are not duplicated in the BrainVision marker-derived `*_events.tsv` tables here and remain available in the cited `sub-*.zip` archives at https://zenodo.org/records/8082867.

## Ethics

`EthicsApprovals` quotes *Frontiers in Human Neuroscience* (`10.3389/fnhum.2024.1460139`, Ethics statement) verbatim:
"The studies involving humans were approved by Research Ethics Committee (Institutional Review Board) at Aarhus University, approval number TECH-2022-007."
(The Methods section of the same article also notes protocol approval number `2021-79` by the Research Ethics Committee (Institutional Review Board) at Aarhus University.)
