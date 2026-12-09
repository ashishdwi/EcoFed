# EcoFed

**Privacy-constrained, carbon-aware federated learning with distributed differential privacy.**

EcoFed trains a federated model while choosing *which clients* and *which hours* to use based on how clean each region's electricity is, without trusting the server with the privacy noise:

- Clients add **discrete Gaussian noise shares** and send updates through **secure aggregation** (X25519, AES, Shamir secret sharing, dropout recovery).
- **PC-CAS** picks carbon-aware inclusion probabilities from a small linear program while capping every client's privacy loss; a **budgeted** variant enforces a per-client privacy cap.
- A **carbon ledger** measures FLOPs, bytes and cryptographic CPU time, converts them to energy and emissions with hourly grid data, and reports Monte-Carlo uncertainty.

Everything (training, privacy accounting, carbon accounting, tables and figures) is in one notebook: `EcoFed.ipynb`.

## Quick start

**Kaggle (recommended)**
1. *Code → New Notebook → File → Import Notebook* → choose `EcoFed.ipynb`.
2. *Settings → Accelerator → GPU T4*, *Internet → On*.
3. *Run All*. At the end, download `ecofed_results.zip` from the Output panel.

**Google Colab**: *Runtime → Change runtime type → T4 GPU*, then *Runtime → Run all*.

**Local**
```bash
pip install -r requirements.txt
jupyter notebook EcoFed.ipynb
```

`MODE = "QUICK"` (environment variable `ECOFED_MODE=QUICK`) checks that everything runs in a few minutes; the default `FULL` mode reproduces all results (a few hours on one T4 GPU). Runs are saved one by one in `ecofed_results/runs/`, so an interrupted session continues where it stopped.

## Carbon-intensity data

Without data files the notebook uses a clearly flagged **synthetic** trace. For real results it needs hourly grid carbon intensity for four zones. We used [Electricity Maps](https://www.electricitymaps.com) data, whose licence does not allow redistribution, so **no carbon data are included in this repository**. See [`data/README.md`](data/README.md) for the expected format and how to prepare it.

## Optional experiments

Set these environment variables before running (for example `os.environ["ECOFED_RUN_E3C"] = "1"` in a first cell):

| Variable | Default | Effect |
|---|---|---|
| `ECOFED_MODE` | `FULL` | `QUICK` for a fast smoke test |
| `ECOFED_RUN_E8R` | `1` | Budgeted runs with provable per-client caps |
| `ECOFED_RUN_E3C` | `0` | CIFAR-10 at stronger privacy |
| `ECOFED_SEEDS10` | `0` | Seeds 5–9 for the main comparison |

To reuse earlier results, attach a previous `ecofed_results` folder (containing `runs/*.json`) as an input; only missing runs are trained.

## Output

`ecofed_results.zip` contains `results/tables/*.tex`, `results/figures/*.pdf`, `results/macros.tex` (every number used in the paper) and the raw per-run records in `runs/`.

## Citation

If you use this code, please cite the EcoFed paper. Citation details will be added here.

## License

MIT (see `LICENSE`). Electricity Maps data are subject to their own terms and are not covered by this licence.
