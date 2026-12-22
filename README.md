# SSVEP command reliability

Research code and figure-rendering assets accompanying the manuscript
*Reliable SSVEP-based command generation using multidimensional decoding evidence
and dual-risk constraints: A cross-domain evaluation*.

## Download the code

[Download the research and plotting code archive](SSVEP_BSPC_Research_and_Plotting_Code.zip).
Extract the archive to obtain the directory layout described below, the source manifests, and the plotting inputs.

## Contents

The archived Python files retain their original names, directory identities and
SHA-256 checksums. The research directory contains ten source files (nine unique
files; the frozen copy of `run_STF4B.py` is retained for provenance).

| Archived script | Purpose |
| --- | --- |
| `run_STF2.py` | YSU FBCCA evidence extraction and risk-model experiments |
| `run_STF4B.py` | Multidomain YSU/EXO risk estimation and command authorization |
| `run_STF4C.py` | Final method freeze and external-validation preparation |
| `run_primary_statistics.py` | Primary ablation and paired statistics |
| `run_rule_comparison.py` | Rule-based versus learned gate comparisons |
| `run_comparison.py` | Dual-risk versus composite-risk comparisons |
| `run_replay.py` | Authorization replay with archived recalibration predictions and parameters |
| `run_statistics.py` | Paired decision statistics for recalibration replay |
| `run_ysu_unseen_nc_state_r2.py` | Held-out non-control state experiment |

The `plotting/` directory contains the figure rendering code and aggregate
plotting inputs for Figures 1–7. See the archived `plotting/README.md`
for use and its separately verified dependency environment.

## Data sources

The original EEG datasets are available from their respective repositories;
consult their publications and terms of use.

- YSU v3: https://doi.org/10.6084/m9.figshare.24906300.v3
- Kalunga2016 (EXO): https://zenodo.org/record/2392979
- Han2024: https://zenodo.org/records/10507229
- OpenBMI: https://doi.org/10.5524/100542

Raw EEG, participant-level predictions and caches, fitted model files, and
other intermediate experiment assets are not distributed here.

## Research scripts

The scripts are archived experiment entry points, not a standalone end-to-end
pipeline. They reference their original input archive structure and, where
applicable, require environment variables such as `ROOT`, `BASE`, `OUT`,
`YSU`, `EXO` and `SOURCE`. The unseen-state R2 script additionally expects
the R1 script and the locked protocol as positional inputs.

The scientific computing packages identified by static inspection are listed
in `requirements-research.txt`. Historical package versions were not established
from the archive. No complete raw-data-to-results execution is claimed for this
release. The original upstream preparation, standalone R7 calibration fitting,
R1 unseen-state prerequisites and external-inference scripts are not included
in the supplied source snapshot.

For figure rendering:

```bash
cd plotting
python -m pip install -r requirements-plot-verified.txt
python replot_all.py
```

The plotting inputs are aggregated study results, not generated or simulated
EEG. Rendering does not recompute the underlying experiment statistics.

## Integrity

`SOURCE_MANIFEST.tsv` records the SHA-256 digests of all ten original research
source files. `plotting/SHA256SUMS.txt` records the plotting input and source
digests (relative to `plotting/`). All archived files were verified against
these manifests prior to preparation of this release.
