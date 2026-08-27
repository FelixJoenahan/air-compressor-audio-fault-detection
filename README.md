# Data

This project uses the **Air Compressor Acoustic Fault Diagnosis** dataset,
originally collected at IIT Kanpur from a single-stage reciprocating air
compressor recorded in 8 states (1 healthy + 7 faulty):

> Verma, N.K., et al. "Intelligent Condition Based Monitoring Using Acoustic
> Signals for Air Compressors." *IEEE Transactions on Reliability*, 2016.

A mirrored copy is hosted by MathWorks and can be downloaded directly:

> https://www.mathworks.com/supportfiles/audio/AirCompressorDataset/AirCompressorDataset.zip

## Setup

1. Download and unzip `AirCompressorDataset.zip`.
2. Place the extracted folder here so the structure looks like:

```
data/
├── README.md
└── AirCompressorDataset/
    ├── Bearing/
    ├── Flywheel/
    ├── Healthy/
    ├── LIV/
    ├── LOV/
    ├── NRV/
    ├── Piston/
    └── Riderbelt/
```

Each subfolder holds `.wav` recordings for that class.

### Unknown recordings (optional)

The notebook's final cell demonstrates predictions on a held-out folder of
unlabelled recordings, `data/UnknownRecordings/`. This isn't part of the public
dataset above — it's a custom folder of extra `.wav` files with no ground-truth
label attached, used purely to show the trained model making predictions on new
audio. Add your own `.wav` files there if you want to try this step; otherwise
skip that cell.
