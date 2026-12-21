# Optical-Waveguide-Simulation

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

A Python mode solver for dielectric slab waveguides, extended to 2D waveguides with the effective-index method. It finds the guided **TE and TM modes**, their **effective and group indices**, and explains the physics through two interactive explorers. Every part is validated against an exact solution or an independent method.

It is used by the sibling project [QPSK-Simulation](https://github.com/KarimFakhfakh/QPSK-Simulation), which applies the waveguide's dispersion to a 56 GBaud QPSK signal.

---

## Contents

- [What it does](#what-it-does)
- [Validation results](#validation-results)
- [Repository layout](#repository-layout)
- [Installation and usage](#installation-and-usage)
- [Method in brief](#method-in-brief)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Author and development notes](#author-and-development-notes)

---

## What it does

- Guided **TE and TM modes** of a symmetric step-index slab: effective index n_eff and field profile for every mode.
- **Group index** n_g = n_eff - lambda * dn_eff/dlambda, computed three ways (wavelength finite difference, a field-energy formula, exact analytic).
- **Analytic reference** for all modes through one equation, u tan(u - m pi/2) = p sqrt(V^2 - u^2), with p = 1 for TE and p = (n_core/n_clad)^2 for TM.
- **2D waveguides** (buried channel and rib) by the **effective index method** (EIM), for quasi-TE and quasi-TM, plus an independent 2D scalar finite-difference solver as a reference.
- **Interactive explorers**:
  - `interactive.py`: sliders for width, wavelength and both indices, a TE/TM switch, and live explanations of each parameter.
  - `interactive_eim.py`: a 2D mode map with the two EIM steps shown separately.

---

## Validation results

All numbers are produced by `validate.py`.

### 1D slab solver
Core 2 um wide, n_core = 1.50, n_clad = 1.45, lambda = 1.55 um.

| Check | Result |
|---|---|
| TE0 n_eff, numerical vs exact (dx = 0.01 um) | difference 2.4e-7; field error 7.7e-6 |
| Grid convergence, interface treated as core | first order (error halves when dx halves) |
| Grid convergence, interface index averaged | second order (error falls by 4) |
| TE and TM modes, w = 8 um | 4 modes each, matching the exact count; \|delta n_eff\| <= 2.6e-7 |
| TM grid convergence | second order |
| Group index: finite difference vs energy formula vs exact | agree to 6.5e-7 (modes near cutoff excluded, see Limitations) |

![Grid convergence](figures/te0_figure2.png)

### EIM
| Check | Result |
|---|---|
| EIM with a very tall core vs the exact 1D slab | difference 2.6e-7 |

Against a 2D scalar finite-difference solver (buried channels, n_core = 1.50, n_clad = 1.45):

| W x H (um) | EIM quasi-TE | EIM quasi-TM | 2D scalar | scalar minus nearest EIM |
|---|---|---|---|---|
| 4 x 4 | 1.485878 | 1.485859 | 1.485858 | -6e-7 |
| 6 x 3 | 1.485630 | 1.485335 | 1.485586 | -4e-5 |
| 3 x 3 | 1.479131 | 1.479077 | 1.478882 | -2e-4 |
| 2 x 2 | 1.467539 | 1.467371 | 1.466260 | -1.1e-3 |

The method is accurate for large, strongly guiding cores and degrades for small, weakly guiding ones, because EIM ignores the corner regions. A scalar solver has no polarisation, so it is a different model, not an exact answer.

![EIM versus the 2D scalar solver](figures/eim_figure1.png)

---

## Repository layout

```
solver.py            1D slab modes (TE/TM), analytic solutions, group index
eim.py               2D effective-index method and 2D scalar reference solver
validate.py          validation:  te0 | modes | group | eim | all
interactive.py       1D explorer with sliders and explanations
interactive_eim.py   2D explorer
figures/             saved plots
requirements.txt     numpy, scipy, matplotlib
LICENSE              MIT
```

---

## Installation and usage

Requires Python 3.10 or later with NumPy, SciPy and Matplotlib.

```bash
git clone https://github.com/KarimFakhfakh/optical-waveguide-simulator.git
cd optical-waveguide-simulator
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Run the checks:

```bash
python3 validate.py te0          # TE0 vs exact solution, grid convergence
python3 validate.py modes        # all TE/TM modes vs the analytic equation
python3 validate.py group        # group index, three methods
python3 validate.py eim          # EIM vs the 2D scalar solver
```

`validate.py` also saves its figures as PNG files in `figures/`.

Explore interactively (needs a graphical window; on WSL use Windows 11 with WSLg):

```bash
python3 interactive.py
python3 interactive_eim.py
```

---

## Method in brief

**Slab modes.** For a TE mode the field E_y satisfies d^2E/dx^2 + [k0^2 n(x)^2 - beta^2] E = 0, with E and dE/dx continuous. Central finite differences turn this into a symmetric tridiagonal eigenproblem for beta^2. This is the same mathematics as bound states in a finite potential well. For TM modes the equation is d/dx[(1/n^2) dH/dx] + [k0^2 - beta^2/n^2] H = 0, discretised in flux form with 1/n^2 evaluated between grid nodes so that the interface condition holds exactly.

**Interfaces.** Setting the nodes on an interface to the average of n^2 on both sides gives second-order convergence; assigning them to the core gives first order. The grid is chosen so that the interface falls on a node.

**Effective index method.** Solve a vertical slab to get the effective index of the core column (and of the outer region), then solve a lateral slab using those indices. Quasi-TE modes use the TE equation in the vertical slab and the TM equation in the lateral slab, and the reverse for quasi-TM.

---

## Limitations

- Symmetric cladding only. A waveguide on a substrate with air above needs an asymmetric solver.
- No propagation loss, bend loss or radiation modes; no vector or hybrid modes.
- The simulation box must be several decay lengths (a / wv) wide. Modes close to cutoff decay slowly, and their n_eff is wrong if the box is too small; the validation skips those points and reports how many.
- EIM is approximate at high index contrast (see the table above). For 500 x 220 nm silicon it gives n_eff = 2.49 and n_g = 3.90 (constant indices), against full-vectorial values of about 2.447 and 4.19 [add citation].
- Dispersion is a second derivative of n_eff, so it is much more sensitive to approximation error than n_eff itself.

---

## Roadmap

- b-V diagram and an asymmetric slab solver.
- Directional coupler: supermodes, coupling length, and a tolerance study; then two-photon interference (Hong-Ou-Mandel visibility) versus fabrication error.
- Ring resonator using the group index (free spectral range).
- A propagation-loss model: substrate leakage and sidewall roughness.
- Independent MATLAB/Octave implementation of the mode solver as a cross-check.
- Compare against a full-vectorial open-source mode solver.

---

## Author and development notes

Written by Karim Fakhfakh ([@KarimFakhfakh](https://github.com/KarimFakhfakh)) as a learning and portfolio project. The code was developed with AI assistance (Claude, from Anthropic) for design discussion, code review and numerical cross-checks; all results above were reproduced by running the scripts in this repository.

## License

MIT. See [`LICENSE`](LICENSE).
