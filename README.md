# TopoVoid-0.2B-Acoustic

Pretrained waveform core weight releases and reproducible benchmark artifacts published by **TopoVoid** (https://topovoid.com).

## Weight Releases (TSB-AD Evaluation Core)

Note on naming: `TopoVoid-0.2B-Acoustic` is the product family name. The TSB-AD evaluation releases below contain only the standalone pure waveform anomaly detection encoders (no language model included), intended for reproducible benchmark evaluation on [TheDatumOrg/TSB-AD](https://github.com/TheDatumOrg/TSB-AD).

### Release v0.8.0 (Current)

- Scope: standalone `7.02M`-parameter dual waveform encoders (`5.96M` univariate + `1.06M` multivariate cross-channel waveform core)
- Asset: [`topovoid_02b_acoustic_so4_v08.tvw`](https://github.com/tirpitzia/TopoVoid-0.2B-Acoustic/releases/download/v0.8.0/topovoid_02b_acoustic_so4_v08.tvw) (`28,071,236` bytes)
- SHA-256: `192a9a77dd1e21c3d898136034d7a0cf1be772798f907c174705bc4a8307ead8`
- Runtime behavior: on first run when evaluating `TopoVoid_02B_Acoustic` in `TSB-AD`, the extension downloads the asset into `~/.cache/topovoid/` (or `$XDG_CACHE_HOME/topovoid/`) and verifies its SHA-256 digest before loading into RAM.
- Optional environment variables:
  - `TOPOVOID_ACOUSTIC_WEIGHT_PATH=/path/to/topovoid_02b_acoustic_so4_v08.tvw` for offline execution
  - `TOPOVOID_ACOUSTIC_CACHE_DIR=/path/to/cache` to override the cache directory
  - `TOPOVOID_TSBAD_DEVICE=cpu` to force CPU execution (defaults to CUDA when available, with automatic CPU fallback)

### Release v0.6.0 (Archived)

- Scope: standalone `5.96M`-parameter univariate waveform core
- Asset: [`topovoid_02b_acoustic_so4.tvw`](https://github.com/tirpitzia/TopoVoid-0.2B-Acoustic/releases/download/v0.6.0/topovoid_02b_acoustic_so4.tvw) (`23,826,326` bytes)
- SHA-256: `2b9c930f1a1a8e1546830fce32853b65616be647742b3555c6914dde0ca173c8`

## DCASE 2025 & 2026 Task 2 Benchmark Artifacts

Sanitized official blind evaluation prediction CSVs, official evaluator summary outputs, and SHA-256 checksums for DCASE 2025 Task 2 and DCASE 2026 Task 2 are hosted in [`benchmarks/dcase_task2/`](benchmarks/dcase_task2/README.md).

## Usage Terms

The hosted `.tvw` weight assets are provided for non-commercial academic benchmark verification and reproducibility. For commercial licensing or offline industrial deployment, contact TopoVoid via https://topovoid.com.
