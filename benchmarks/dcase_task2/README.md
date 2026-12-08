# DCASE 2025 & 2026 Task 2 Official Blind Evaluation Verification Bundle

This directory contains the official evaluation-set prediction CSVs (`anomaly_score_*.csv` and `decision_result_*.csv`), unmodified NTT evaluator outputs, and SHA-256 checksums for **TopoVoid** on **DCASE 2025 Task 2** (8 machine types, 1,600 evaluation clips) and **DCASE 2026 Task 2** (5 machine types, 1,000 evaluation clips).

All CSVs were exported in a single blind evaluation pass using one unified configuration across both years, with zero per-machine tuning and zero access to evaluation-set statistics.

## 10-Second One-Click Verification

Run the 3 commands below inside `benchmarks/dcase_task2/` to clone the unmodified official NTT evaluators and reproduce **62.58%** (DCASE 2025) and **70.41%** (DCASE 2026) directly from `submissions/`:

```bash
git clone --depth 1 https://github.com/nttcslab/dcase2025_task2_evaluator.git /tmp/dcase25_eval && git clone --depth 1 https://github.com/nttcslab/dcase2026_task2_evaluator.git /tmp/dcase26_eval
ln -sfn "$PWD/dcase2025/submissions" /tmp/dcase25_eval/teams/TopoVoid && (cd /tmp/dcase25_eval && python3 dcase2025_task2_evaluator.py --teams_root_dir=./teams --dir_depth=2 --out_all=True)
ln -sfn "$PWD/dcase2026/submissions" /tmp/dcase26_eval/teams/TopoVoid && (cd /tmp/dcase26_eval && python3 dcase2026_task2_evaluator.py --teams_root_dir=./teams --dir_depth=2 --out_all=True)
```

Inspect the reproduced official scores and verify all 148 CSV checksums:

```bash
cut -d, -f1-5 /tmp/dcase25_eval/teams_additional_result/teams_official_score.csv /tmp/dcase26_eval/teams_additional_result/teams_official_score.csv
sha256sum -c SHA256SUMS.txt
```

> Environment note: Requires Python 3.10 or 3.11 with `numpy`, `scipy`, `scikit-learn`, `pandas`, and `matplotlib` (the upstream NTT evaluator scripts import stdlib `distutils.util.strtobool`).

## Official Blind Evaluation Summary

Official score is the DCASE Task 2 harmonic mean across all machine types over Source AUC, Target AUC, and pAUC (FPR <= 0.1).

| Benchmark (Evaluation Set) | System | Official Score (H-Mean) | Arithmetic Mean | Source H-Mean | Target H-Mean | Official #1 Reference |
|---|---|---:|---:|---:|---:|---|
| **DCASE 2025 Task 2** (8 machines) | **`TopoVoid_v31_Rung3`** (locked unified) | **62.58%** (`0.625812`) | 69.64% | 73.01% | 57.91% | `Wang_MYPS`: 61.63% (`+0.95 pp`) |
| **DCASE 2026 Task 2** (5 machines) | **`TopoVoid_v31_Rung3`** (locked unified) | **70.41%** (`0.704117`) | 77.11% | 78.65% | 72.42% | `Fujimura_MERL`: 70.24% (`+0.17 pp`) |

Blind ablation rungs exported in `submissions/` under the exact same single-shot protocol:

| System | DCASE 2025 Eval (H-Mean) | DCASE 2026 Eval (H-Mean) |
|---|---:|---:|
| `TopoVoid_v31_SO4_Solo` | 57.98% (`0.579777`) | 59.67% (`0.596679`) |
| `TopoVoid_v31_Rung0` | 62.02% (`0.620181`) | 62.28% (`0.622758`) |
| `TopoVoid_v31_Rung1` | 62.88% (`0.628796`) | 64.75% (`0.647466`) |
| `TopoVoid_v31_Rung2` | 63.14% (`0.631431`) | 68.53% (`0.685284`) |
| **`TopoVoid_v31_Rung3`** (locked unified) | **62.58%** (`0.625812`) | **70.41%** (`0.704117`) |

## Directory Layout

- `dcase2025/submissions/`: Official DCASE 2025 `anomaly_score_*.csv` and `decision_result_*.csv` files across all 8 evaluation machine types.
- `dcase2025/evaluator_results/`: Per-system CSV reports emitted by `dcase2025_task2_evaluator.py`.
- `dcase2025/evaluator_additional/`: Official leaderboard summary CSVs (`teams_official_score.csv`, `teams_official_score_paper.csv`, `teams_section_00_auc.csv`, `teams_section_00_score.csv`).
- `dcase2026/submissions/`: Official DCASE 2026 `anomaly_score_*.csv` and `decision_result_*.csv` files across all 5 evaluation machine types.
- `dcase2026/evaluator_results/`: Per-system CSV reports emitted by `dcase2026_task2_evaluator.py`.
- `dcase2026/evaluator_additional/`: Official leaderboard summary CSVs (`teams_official_score.csv`, `teams_official_score_paper.csv`, `teams_section_00_auc.csv`, `teams_section_00_score.csv`).
- `SHA256SUMS.txt`: SHA-256 digests for all 148 CSV files in this directory.
