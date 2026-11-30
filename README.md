[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001019-blue)](https://doi.org/10.82901/nemar.nm001019)

# Your turn, my turn. Neural synchrony during mother-infant proto-conversation.

NEMAR BIDS-NIRS copy of a public data release (OSF project fx4ud), converted to SNIRF. Please cite the original release and paper.

## Dataset type: derivative

- The release holds only processed haemoglobin time series (HbO and HbR); the raw fNIRS recordings are not public. The paper states: "The conditions of our ethics approval do not permit public archiving of raw fNIRS and video data."
- dataset_description.json therefore says DatasetType "derivative", with the upstream processing in GeneratedBy.

## Processing applied before release (as described by the source)

- Quoted from the associated paper (doi:10.1098/rstb.2021.0488, Methods): "fNIRS measurements were processed using MATLAB-based functions derived from Homer 2. Raw data were converted into optical density. Next, optical density data were motion-corrected with a wavelet-based algorithm with an interquartile range of 0.5. Motion-corrected time series were further visually inspected during a quality check procedure. Before continuing, we removed 22.87% of the channels from both mother and child from further analyses due to bad signal-to-noise ratio and motion artefacts. Then, slow drifts and physiological noise were removed from the signals using a band-pass second-order Butterworth filter with 0.01 and 0.5 Hz cut-offs. Based on the modified Beer-Lambert law, we converted the filtered data to changes (uMol) in HbO and HbR."
- Acquisition, from the same paper: two NIRSport 8-8 devices (NIRx) in tandem, wavelengths 760 and 850 nm, sampling frequency 7.81 Hz, eight sources and eight detectors per probe set giving 22 measurement channels.

## Contents of this copy

- 132 recordings, one per participant. Each is the single segment stored in a release file RNB_d<dyad>_02b_trial_002.mat (FieldTrip structure data_trial.sub1 / data_trial.sub2), about 90 s at 7.8125 Hz.
- 71 dyad files are in the release; a participant is converted when at least one channel has finite HbO and HbR for the whole segment (132 of 142).
- Subject labels are sub-d<dyad><1|2> for sub1/sub2 of each dyad file. The release files do not say which of sub1/sub2 is the mother and which is the infant, so no role column is given.
- The release does not name the experimental condition of trial 002. The BIDS task label `interaction` was chosen for this copy and is not a source term.
- Overlap with another NEMAR dataset: 51 of the 71 release files are byte-identical (same MD5) to files in the folder fNIRS_FP (free play) of the companion OSF project sr6hf (NEMAR nm001041, same study cohort), and 4 are identical to files in its folder fNIRS_DW. In that project's own scripts data_trial.sub1 is read as the infant and data_trial.sub2 as the mother.
- Other release content (wavelet coherence results, connectivity tables, vocalisation turn-taking logs, R/MATLAB scripts) is not included; see the OSF project.

## Channels, optodes and units

- The source labels its channels Chn01 to Chn22 and stores no source-detector pairing and no optode positions. In this copy channel Chn<k> is written as S<k>_D<k>: S<k> and D<k> are placeholder labels that index the source channel, not physical optodes. The optode counts in the *_nirs.json sidecars (22/22) count these placeholders; the paper reports 8 sources and 8 detectors per probe set.
- Channels that the depositors rejected are NaN in the release and are omitted from the recording; the channel number in the name is the source channel number.
- optodes.tsv coordinates are n/a.
- Units: the release files do not state a unit. The paper says the data were converted to "changes (uMol)". channels.tsv units are n/a.

## Source and licence

- Repository: OSF, https://osf.io/fx4ud ("Your turn, my turn. Neural synchrony during mother-infant proto-conversation.")
- Creators (OSF contributors): Trinh Nguyen, Lucie Zimmer, Stefanie Hoehl
- Licence stated by the OSF project: CC-By Attribution 4.0 International (CC-BY-4.0)
- Associated paper: Nguyen T, Zimmer L, Hoehl S (2023) Your turn, my turn. Neural synchrony in mother-infant proto-conversation. Phil. Trans. R. Soc. B 378:20210488. doi:10.1098/rstb.2021.0488

## Ethics

- "The local Ethics Committee approved the study (reference no. 00352)." (paper, Ethics section)

## Conversion notes

- FieldTrip .mat (HDF5) segments were written to SNIRF as processed HbO/HbR (dataType 99999) without any further signal processing.
- Acquisition dates are not kept (SNIRF MeasurementDate is the placeholder 1900-01-01).
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- Optode positions are not given by the source and are stored as NaN in the SNIRF probe.
- No `dataUnit` is stored: the source does not state the unit of the concentration values. A reader that assumes a default unit (MNE-Python assumes mol/l) applies its own assumption.
- All 132 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
