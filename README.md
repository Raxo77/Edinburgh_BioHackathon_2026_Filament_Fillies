# Filament Detection

A web-based microscopy analysis tool for detecting and tracking filamentous
structures in time-lapse fluorescence microscopy images of yeast cells
(URA7/URA8). Users upload multi-channel TIF stacks via a browser UI; the
server splits channels, runs Cellpose segmentation + Frangi-based filament
detection + a statistics/tracking pipeline, and results are visualised in a
React frontend with playback, per-track inspection, and metrics dashboards.

Live deployment: <https://www.filament-tracker.co.uk>

## Features

- Upload multi-channel TIF stacks via a browser UI
- Automated channel splitting, segmentation (Cellpose), and Frangi-based
  filament detection
- Filament classification (length, lifecycle) and cell/filament tracking
- Interactive results: frame playback, per-track inspection, metrics dashboard
- Hyperparameter tuning page with live pipeline runs
- Synthetic data generation and hyperparameter optimisation utilities

## Repository layout

```
├── frontend/          React 19 + Vite + Tailwind SPA (Upload / Tuning / Results)
├── server/            Flask API (upload_server.py) + nginx/systemd configs
├── src/biohack/       Python analysis pipeline package
│   ├── split_tiffs.py           Multi-channel TIF → per-frame PNGs
│   ├── image_detection.py       Frangi vesselness filament detection
│   ├── filament_statistics.py   Cellpose segmentation, tracking, statistics
│   ├── statistics_helper.py     Tracking/episode/lineage helpers
│   ├── experiment_config.py     ExperimentConfig dataclass
│   ├── data_gen.py              Synthetic labelled data generator
│   └── detection_hpo.py         Optuna hyperparameter search
├── config/            image_detection.yaml (annotated hyperparameters)
├── test/              Sample cell_tracks CSV used as pipeline fallback
├── docs/              architecture.md (system design), spec.md
└── data/              Local-only research data (gitignored — see DATA_REGISTER.md)
```

## Quickstart

### Backend

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Optional: Stripe checkout support
export STRIPE_SECRET_KEY=...
export STRIPE_PRICE_ID=...

python server/upload_server.py     # serves API on :8080
```

### Frontend

```bash
cd frontend
npm install
npm run dev                        # http://localhost:5173
                                   # /api and /data are proxied to :8080
```

### Data

Place microscopy datasets under `data/` (see `data/DATA_REGISTER.md` for the
expected layout). Datasets are not tracked in git.

## Pipeline overview

```
TIF stack → channel split (BF + GFP) → per-frame Frangi filament masks
         → Cellpose cell masks → cell tracking across frames
         → filament episodes per cell → CSVs + diagnostic overlays
```

See `docs/architecture.md` for the full system design (frontend, API,
deployment) and `docs/spec.md` for the original product spec.

## License

MIT — see [LICENSE](LICENSE).
