# OLED Performance Predictor

[![CI](https://github.com/Quantum-Materials-Technologies/OLED-performance-predictor/actions/workflows/ci-and-release.yml/badge.svg?branch=main)](https://github.com/Quantum-Materials-Technologies/OLED-performance-predictor/actions/workflows/ci-and-release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> [!IMPORTANT]
> This is a student-built teaching prototype, not a validated OLED predictor.
> The dataset mixes organic solar cell and OLED devices: 64 of its 89 rows are
> solar cell blends, some values are inconsistent, and some blend ratios are
> corrupted. Do not use its predictions for research or device design.

OLED Performance Predictor is a Streamlit application that uses machine learning
to estimate organic light-emitting diode (OLED) performance from material blend
properties and device parameters. It includes a dataset overview, model training,
and predictions for efficiency, lifetime, and turn-on voltage.

It is intended for researchers, students, and engineers exploring OLED
materials and device performance. Predictions are exploratory estimates, not a
substitute for experimental validation.

## Quick start

From the repository root, with Python 3.11 installed:

```bash
git clone https://github.com/Quantum-Materials-Technologies/OLED-performance-predictor.git
cd OLED-performance-predictor
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
streamlit run app.py
```

Open the URL printed by Streamlit. The app reads `Blend_updated_csv.csv` and
the saved models from `models/`; run it from the repository root. The **Train
Models** button overwrites saved model files in `models/`. Only load model files
from sources you trust.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md)
for development and testing guidance.

The CI and Release workflow runs tests on pushes to `main` when `tests/` exists.
Its manual dispatch creates release `v0.1.0` from the selected ref; it fails if
that release already exists.

## Credits

Original author: Jawad Amjad ([@Entangled-Jawad](https://github.com/Entangled-Jawad))

## Maintainer

[@luckycharmer](https://github.com/luckycharmer)

## License

This project is available under the [MIT License](LICENSE).
