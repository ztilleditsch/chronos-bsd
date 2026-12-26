<p align="center"><img src="assets/chronos-bsd-logo.svg" alt="Chronos-BSD" width="420"></p>
<p align="center">by <a href="https://zt-illeditsch.at"><img src="assets/zt-illeditsch-logo-kompakt.svg" alt="zt illeditsch" width="150" align="absmiddle"></a></p>

# Chronos-BSD

**Open-source core for return period calibration of rockfall block size distributions**

Chronos-BSD fits continuous distributions (genexpon, weibull_min, lognorm) to rockfall block size
samples, calibrates them to return periods with a marked Poisson point process, and exports
volume-bounded synthetic block lists for trajectory simulators (RAMMS::Rockfall, Rockyfor3D, THROW).

* Web demo (example datasets): https://demo.chronos-bsd.at
* Paper: Illeditsch, M. (in preparation). Return periods for rockfall design blocks: calibrating block size
  distributions with a marked Poisson process (Chronos-BSD). *Engineering Geology*.
* Archive: Zenodo, https://doi.org/10.5281/zenodo.25659142 (all versions)

## What is open source, what is Pro

| | This repository (MIT) | Chronos-BSD Pro |
|---|---|---|
| Calculation core `core.py` (fitting, AIC/BIC, Garwood limits, calibration, sampling) | ✓ | ✓ |
| Unit tests and scripts reproducing all results of the paper | ✓ | – |
| Web demo with the two published example datasets | ✓ | – |
| Graphical interface for your own block surveys (volume or mass) | – | ✓ |
| Private hosting, support | – | ✓ |

The full method is available here: every result in the paper can be reproduced with `core.py` and
`paper/make_paper_outputs.py`. Chronos-BSD Pro: office@zt-illeditsch.at, https://zt-illeditsch.at

## Use the core in Python

```python
import core

values, _, _ = core.parse_values(open("my_blocks_m3.txt").read())
fits = core.fit_all(core.volumes_to_axes(values))
dist, params = core.MODELS["lognorm"], fits["lognorm"]["params"]
lam0 = core.calibrate_lambda0(dist, params, v_anchor=1.0, t_anchor=25)
print(core.design_volume(dist, params, lam0, return_period=150))
```

## Run the web demo locally

```bash
pip install -r requirements.txt
streamlit run chronos_bsd_demo.py
```

Tested with Python 3.13 and Streamlit 1.67.

## Repository contents

| File | Content |
|---|---|
| `core.py` | Calculations without Streamlit (fitting, AIC/BIC, Garwood limits, calibration, sampling) |
| `chronos_bsd_demo.py` | Streamlit web demo (example datasets only) |
| `tests/test_core.py` | Unit tests (`python -m pytest tests/`) |
| `paper/make_paper_outputs.py` | Reproduces all case-study tables and Figures 2–5 of the paper: `python paper/make_paper_outputs.py . paper/out` |
| `blocklist_*.txt` | Block volumes in m³, one value per line |

## Datasets

| File | Site / lithology | n | Use in paper | Source |
|---|---|---|---|---|
| `blocklist_patergassen_metasandstone_RBSD_32_m3.txt` | Patergassen, meta-sandstone (talus) | 32 | Case study 1 | WLV (J. T. Sausgruber) |
| `blocklist_obersee_dolomite_barriers_1988-2017_491_m3.txt` | Obersee, dolomitized Dachstein limestone (barriers, 279 m, 1988–2017) | 491 | Case study 2 | ÖBB-Infrastruktur AG (H. J. Laimer) |

## Licence

Code: MIT (see `LICENSE`). Datasets: CC BY 4.0 (see `LICENSE-DATA.md`).

## How to cite

Please cite the paper and the software archive (see `CITATION.cff`).
