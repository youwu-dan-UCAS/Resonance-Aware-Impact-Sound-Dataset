# Resonance-Aware Impact Sound Dataset

This dataset accompanies *Resonance-Aware Geometric Parameter Estimation from Impact Sounds*. It contains 78 physical specimens, 276 simulation training geometries, and 60 simulation validation geometries.

The arrays contain **preprocessed time-domain audio** at the input to acoustic descriptor extraction. Geometry values and split memberships accompany the audio.

| Domain | Objects | Groups per object | Impact events | Channel histories | Audio arrays |
|---|---:|---:|---:|---:|---:|
| Physical | 78 | 5 | 4,680 | 9,360 | 390 |
| Simulation | 336 | 1 | 4,032 | 8,064 | 336 |

## Dataset structure

```text
Resonance-Aware-Impact-Sound-Dataset/
├── README.md
├── Physical/
│   ├── geometry.csv
│   ├── recordings.csv
│   ├── splits.csv
│   └── audio/
└── Simulation/
    ├── geometry.csv
    ├── recordings.csv
    ├── splits.csv
    └── audio/
```

The physical and simulation datasets are distributed as separate ZIP archives. Extract both archives into the same directory as this README before loading the data.

## Audio format and indexing

Each file is a NumPy NPY array with shape `(12, 2, 6144)` and data type float32. The axes are impact site, receiver channel, and time sample. At 48,000 Hz, each channel history lasts 128 ms. The full waveform member was copied byte for byte from its saved experiment container. Each group file contains 24 indexed channel histories.

Physical names follow `Physical/audio/<object_id>/<impact_group>.npy`, where the original group name ends in `_R1` through `_R5`. Simulation names follow `Simulation/audio/<object_id>/<object_id>.npy`. Paths in the CSVs are relative to this dataset root.

```python
from pathlib import Path
import csv
import numpy as np

root = Path(".")  # directory containing this README
with (root / "Physical" / "recordings.csv").open(newline="") as f:
    row = next(csv.DictReader(f))

group = np.load(root / row["path"], allow_pickle=False)
assert group.shape == (12, 2, 6144)  # site, receiver channel, time sample
trace = group[int(row["site_index"]), int(row["channel_index"]), :]
time_s = np.arange(trace.size) / int(row["sample_rate_hz"])
```

The site index runs from 0 through 11. The nominal grid uses azimuths 0°, 90°, 180°, and 270° crossed with heights 0.25H, 0.50H, and 0.75H. These are acquisition labels for the physical specimens. The simulated receiver coordinates in the index are nominal lab-frame positions in meters. The physical channel numbers identify the two synchronous microphones. Receiver coordinates for physical recordings are unspecified. Two channels represent the same impact.

A physical impact group contains one event at each site, with a common repeat rank determined within each site. Each specimen has five such groups. The nominal relative-height reference is the specimen height. Simulation provides one group for each geometry, with repeat_number set to 1 as an indexing convention.

## Preprocessing performed in the experiments

**Physical.** The source files were dual-microphone recordings stored as paired 96 kHz, 24-bit mono WAV files. For 19 specimens, the WAV files were decoded to floating-point amplitudes, and previously determined onset coordinates were used for cropping. For the remaining 59 specimens, PCM amplitudes were converted to floating point by scaling left-aligned int32 values by 2^31. For these 59 specimens, the onset detector operated on the native-rate signals using a zero-phase fourth-order Butterworth band-pass filter (1–18 kHz), 1 ms blocks, and the square root of the five-block smoothed mean-square envelope. The detector used the first 150 blocks to estimate the median and scaled MAD, an onset threshold of max(median + 8 MAD, 0.1 × envelope peak, 1e-12), and a search window of up to 100 ms before the envelope maximum.

For each pair, the common crop time was the earlier channel onset. Each full trace was decimated from 96 to 48 kHz with polyphase resampling by 1/2, a 255-tap FIR with a 22 kHz cutoff and Kaiser beta 8.6, and constant padding. Both channels were cropped at round(48,000 × common onset time) for 6144 samples. This preserves the relative timing of the channels. The release uses the saved float32 audio amplitude scale. No per-recording peak or RMS normalization was applied in that preprocessing. Amplitudes should not be interpreted as calibrated sound pressure.

**Simulation.** The numerical observations are synthetic acoustic proxy signals. The saved observations incorporate the simulation's configured force-gain variation and additive noise. The native 192 kHz histories were reduced to 96 kHz by polyphase resampling (1/2, 255-tap FIR, 44 kHz cutoff, Kaiser beta 8.6, constant padding). The same onset detector, common pair start, 96-to-48 kHz conversion and 6144-sample crop described for the newer physical cohorts were then applied. The resulting arrays retain the saved proxy amplitude scale.

## Metadata fields

- **geometry.csv**: object_id identifies the specimen or simulated geometry. H_mm is axial height, Do_mm is outer diameter, and t_mm is the thickness of one wall, all in millimeters. Physical values are measured reference dimensions. The three nominal_ fields in Physical are nominal dimensions in millimeters. Simulation values are the dimensions specified for the numerical geometry.
- **recordings.csv**: path is the relative NPY path. object_id joins to geometry.csv. impact_group identifies the array. site_index and channel_index are zero-based array indices. relative_height is height divided by H. azimuth_deg is the site azimuth in degrees. repeat_number is the one-based repeat rank. microphone is the one-based receiver number. sample_rate_hz, samples, and duration_s describe each indexed trace. The three receiver_lab_*_m fields in Simulation give lab-frame receiver coordinates in meters.
- **splits.csv**: protocol identifies the experiment split family. split_id identifies a fold or fixed partition within that family. object_id identifies the specimen or geometry. role is train, validation, or test for that partition. Group and channel histories inherit their object's membership. Group splitting across roles would violate the evaluation design.

Physical `primary_cv` gives the five specimen-level folds, with three 62/16 and two 63/15 train/test partitions. The impact sampling experiments use these same memberships. Physical `tuned_inner_cv` provides the three inner train/validation folds within each outer training set used for baseline parameter selection. Simulation `main` specifies the fixed 276/60 training and validation partition. Simulation `baseline_inner_cv` gives the three train/validation folds within the 276 training geometries used for baseline parameter selection.

## Citation

If you use this dataset in your research, please cite the associated manuscript:

Youwu Dan, Siqing Zhang, Hu Su, Qian Liang, Longzheng Xiong, and Wei Zou. *Resonance-Aware Geometric Parameter Estimation from Impact Sounds.*

Full bibliographic information will be updated upon publication.
