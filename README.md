# TrustSignal

Repository: `fake-news-detector-AI-NLP`

![CI](https://github.com/N-PRANAV-SAI/fake-news-detector-AI-NLP/actions/workflows/ci.yml/badge.svg)

Explainable claim-triage dashboard that combines stylistic ML scoring, evidence signals, and an abstention band for human review.

## Live Demo
- App: https://fake-news-detector-ai-nlp-jx9pxbx5uyptxtmvkatna2.streamlit.app/ (Streamlit free tier, first load may take ~30s if asleep)
- Walkthrough video: https://youtu.be/Ng1MnwLPGd0?si=7Vk8n5NChaqyTGMC

## Screenshots

| Operations Dashboard | Risk Score & Verdict | Model Diagnostics |
|---|---|---|
| ![TrustSignal Dashboard](assets/screenshots/home.png) | ![TrustSignal Workflow](assets/screenshots/demo-workflow.png) | ![TrustSignal Diagnostics](assets/screenshots/results.png) |

## Results

| Metric | Value | Sample Size / Setup | Caveat |
|---|---|---|---|
| Holdout Accuracy (TF-IDF + LogReg) | `99.26%` | `N=408` holdout from `2,038` deduplicated articles (`outputs/metrics.json`) | Source-confounded dataset (`1.000` Reuters-vs-blog separability); overstates real-world performance |
| Holdout ROC-AUC / Macro F1 | `0.9999` / `0.9926` | Same holdout split (`source_artifacts_stripped: true`) | `out_of_source_holdout` is `null`; generalization to unseen publishers is untested |
| Automated tests | `24` pytest passed | Offline test suite (`tests/`) | CI also runs Ruff and training smoke checks |

## Architecture
- Articles are deduplicated via SHA-256 `content_hash` and stored in SQLite/PostgreSQL alongside claims, evidence, predictions, and analyst reviews.
- A calibrated TF-IDF + Logistic Regression pipeline feeds a 0–100 composite Risk Score (`0.50 ML + 0.30 Evidence + 0.20 Source`).
- Borderline scores trigger an `UNCERTAIN` abstention band for manual review; Streamlit (`src/company_dashboard.py`) and FastAPI expose triage and diagnostics.
- Diagram: [docs/architecture.md](docs/architecture.md)

## Run Locally
```powershell
pip install -r requirements.txt
streamlit run src/company_dashboard.py
pytest -q
```

## Limitations & Known Issues
- **Severe source confounding (`1.000`):** In `outputs/metrics.json`, `source_confounding.confounding_score` is `1.0` (`politicsNews` has `992 REAL / 0 FAKE`; `News` has `0 REAL / 999 FAKE`). The `99.26%` accuracy measures dataset source/style separability, not general fact-checking accuracy.
- **No out-of-source holdout:** `out_of_source_holdout` is `null` in `outputs/metrics.json`; testing on external benchmarks (e.g., LIAR or FakeNewsNet) is still needed.
- **Demo/live evidence scope:** Local tests run offline without guaranteed live external fact-check API coverage.
