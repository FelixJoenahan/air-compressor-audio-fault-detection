# Air Compressor Fault Detection from Acoustic Signals

Classifying air compressor health state from raw audio recordings alone —
detecting one healthy state and seven distinct fault types (valve leaks, worn
bearings, piston ring wear, and more) from the sound of the machine running.

## Overview

- **Task:** 8-class classification (`Healthy` + 7 fault types) from `.wav`
  audio recordings
- **Data:** [Air Compressor Acoustic Fault Diagnosis dataset](data/README.md)
  (IIT Kanpur / MathWorks-hosted), 1,776 recordings total
- **Features:** 13-coefficient MFCCs (mean-pooled over time) via `librosa`
- **Model:** Random Forest (100 trees)

## Results

| Metric | Result |
|---|---|
| Test accuracy | **97.5%** (347/356 correct) |
| Train / test split | 1,420 / 356 (80/20, stratified by class order) |

Confusion matrix (rows = true class, columns = predicted):

```
              Flywheel Bearing LIV Piston NRV Riderbelt LOV Healthy
Flywheel          37      0    0    0     0     0        0     0
Bearing            2     52    0    0     0     0        0     0
LIV                0      0   40    0     0     0        0     0
Piston             1      0    0   37     0     0        0     0
NRV                0      0    0    0    38     0         0    0
Riderbelt          0      1    1    0     0    44         1    0
LOV                0      0    0    0     1     2        45    0
Healthy            0      0    0    0     0     0         0   54
```

Nearly all classes are separated perfectly by MFCCs alone. The only real
confusion is a small cluster between **Riderbelt, LOV, and NRV** — mechanically
adjacent faults that likely produce similar acoustic signatures — plus a couple
of Bearing/Flywheel and Piston/Flywheel mix-ups.

The notebook's final cell also runs the trained model on 23 additional
unlabelled recordings as a demonstration of inference on new audio (see
[`data/README.md`](data/README.md) for what that folder is).

## Repo structure

```
.
├── air_compressor_fault_detection.ipynb   # feature extraction → training → evaluation
├── data/
│   └── README.md                          # dataset source & download instructions
├── requirements.txt
└── .gitignore
```

## Methodology

1. **Feature extraction** — each `.wav` file is loaded at its native sample
   rate, 13 MFCCs are computed per frame, then mean-pooled across time into a
   single 13-dimensional feature vector per recording
2. **Split** — 80/20 train/test split (`random_state=42`)
3. **Model** — Random Forest classifier, 100 trees, evaluated on accuracy and a
   full confusion matrix
4. **Inference demo** — the trained model is applied to a separate folder of
   unlabelled recordings to show end-to-end prediction on new audio

## Running it

```bash
git clone <this-repo-url>
cd <repo-folder>
pip install -r requirements.txt
```

Then follow [`data/README.md`](data/README.md) to download the dataset into
`data/`, and run the notebook top to bottom:

```bash
jupyter notebook air_compressor_fault_detection.ipynb
```

## Limitations

- Mean-pooling MFCCs over time discards all temporal structure within a
  recording — a sequence model (e.g. an LSTM on framewise MFCCs) could likely
  resolve the remaining Riderbelt/LOV/NRV confusion
- No cross-validation — results are from a single train/test split
- No hyperparameter tuning on the Random Forest (default-ish settings, 100
  trees)
