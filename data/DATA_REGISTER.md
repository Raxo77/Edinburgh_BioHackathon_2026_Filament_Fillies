# Data Register

Local-only overview of microscopy datasets. **This directory is gitignored —
none of the data below is tracked in the repository.**

## Layout

```
data/
├── archive/
│   ├── raw/                  Raw multi-channel TIF stacks, organised by experiment
│   │   ├── initial_release/
│   │   ├── z_ch20_URA7_URA8_001/
│   │   └── z_ch20_URA7_URA8_002/
│   └── annotated/            Hand-annotated ground truth
│       ├── annotated_data.pkl
│       └── masks/            Per-frame instance masks (.tif), e.g.
│                             ch20_URA7_URA8_001-crop{1,2,3}_frame_N_mask.tif
│                             (~64 annotated crops/frames)
├── live/
│   └── unprocessed/          Unprocessed TIRF/time-lapse stacks, e.g.
│                             ch20_URA7_URA8_001_Brightfield_GFP_z01_cropped.tiff
└── synthetic/
    ├── images/               synthetic_0000.tif … synthetic_49999.tif
    └── masks/                Paired filament masks (same count)
                             (50k synthetic image/mask pairs for training)
```

## Notes

- `synthetic/` pairs are used to fine-tune segmentation models (see
  `src/biohack/data_gen.py` for the generator; calibration based on the 64
  annotated masks above).
- The web app reads datasets from `server_data/` on the deployment host,
  populated by `POST /api/upload` — it does not read this directory directly.
