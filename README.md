# Optical Waveguide Simulation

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
- [Troubleshooting](#troubleshooting)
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

![Grid convergence](Scripts/figures/te0_figure2.png)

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

![EIM versus the 2D scalar solver](Scripts/figures/eim_figure1.png)

---

## Repository layout

```
Scripts/
    solver.py            1D slab modes (TE/TM), analytic solutions, group index
    eim.py               2D effective-index method and 2D scalar reference solver
    validate.py          validation:  te0 | modes | group | eim | all
    interactive.py       1D explorer with sliders and explanations
    interactive_eim.py   2D explorer
    figures/             saved plots (created by validate.py)
requirements.txt         numpy, scipy, matplotlib
README.md
LICENSE                  MIT
```

---

## Installation and usage

**Requirements:** Python 3.10 or later and `git`. The packages (NumPy, SciPy, Matplotlib; see `requirements.txt`) are installed into a virtual environment inside the project folder, so nothing depends on what is already on your machine and nothing outside the folder is changed.

Pick the section for your terminal. Run every command from the **main folder** (the one containing `requirements.txt`) unless a step says `cd Scripts`.

### If you're on Ubuntu terminal

```bash
# 1. get the code
git clone https://github.com/KarimFakhfakh/Optical-Waveguide-Simulation.git
cd Optical-Waveguide-Simulation

# 2. create the environment and install the packages (main folder)
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt

# 3. test the installation (no window opens)
cd Scripts
MPLBACKEND=Agg python validate.py te0
```

On Ubuntu or Debian, if `python3 -m venv` fails with "ensurepip is not available", run `sudo apt install python3-venv` first.

Later, in a new terminal, activate the environment again with `source venv/bin/activate` (from the main folder) before running anything.

Run the checks (from `Scripts/`):

```bash
python validate.py te0          # TE0 vs exact solution, grid convergence
python validate.py modes        # all TE/TM modes vs the analytic equation
python validate.py group        # group index, three methods
python validate.py eim          # EIM vs the 2D scalar reference
```

Explore interactively (needs a graphical window; on WSL use Windows 11 with WSLg):

```bash
python interactive.py
python interactive_eim.py
```

### If you're on Windows PowerShell

On Windows, use `py` (not `python3`) and backslashes. `source` does not exist in PowerShell. The commands below call the environment's Python directly, so you never need to activate it and script permissions are not an issue.

```powershell
# 1. get the code
git clone https://github.com/KarimFakhfakh/Optical-Waveguide-Simulation.git
cd Optical-Waveguide-Simulation

# 2. create the environment and install the packages (main folder)
py -m venv venv
venv\Scripts\python.exe -m pip install -r requirements.txt

# 3. test the installation (no window opens)
cd Scripts
$env:MPLBACKEND="Agg"
..\venv\Scripts\python.exe validate.py te0
```

Run the checks (from `Scripts\`):

```powershell
..\venv\Scripts\python.exe validate.py te0
..\venv\Scripts\python.exe validate.py modes
..\venv\Scripts\python.exe validate.py group
..\venv\Scripts\python.exe validate.py eim
```

Explore interactively (clear the setting from step 3 first so that windows can open):

```powershell
Remove-Item Env:MPLBACKEND
..\venv\Scripts\python.exe interactive.py
..\venv\Scripts\python.exe interactive_eim.py
```

No git? On the repository page choose Code, then Download ZIP, extract it, and open the terminal in the extracted folder instead of the `git clone` step. Python is missing on Windows? Install it from python.org and tick "Add python.exe to PATH".

### Check that it works

Step 3 takes a few seconds. Its output must start with:

```
--- A. TE0 analytical validation ---
V = 1.55684071   analytic n_eff = 1.48233894   numerical = 1.48233871   diff = 2.367e-07
```

and two PNG files (`te0_figure1.png`, `te0_figure2.png`) are written to `Scripts/figures/`. If the numbers match, the installation is correct. The warning "FigureCanvasAgg is non-interactive" is expected here.

---

## Troubleshooting

**The plot window opens but stays blank (WSL on Windows).** The window appears, with the Linux icon, but no graph is drawn. This is a graphics problem in WSLg, not a problem in the code. Try, in this order:

1. Update WSL. In **PowerShell on Windows** (not Ubuntu) run `wsl --update`, then `wsl --shutdown`, and reopen Ubuntu. This fixed it in testing.
2. Use software rendering: `export LIBGL_ALWAYS_SOFTWARE=1`, then run the script again.
3. Use the Tk backend: `sudo apt install python3-tk`, then `MPLBACKEND=TkAgg python interactive.py`.

**No display available, or you only want the images.** `validate.py` saves its plots without needing a window:

```bash
MPLBACKEND=Agg python validate.py te0
```

The PNG files are written to `Scripts/figures/`. The warning "FigureCanvasAgg is non-interactive" is expected in this mode.

**`ModuleNotFoundError: No module named 'numpy'`.** The virtual environment is not active. In bash run `source venv/bin/activate` from the repository root and try again. In PowerShell call `..\venv\Scripts\python.exe` as shown above.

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
- EIM is approximate at high index contrast (see the table above), and its error grows as the core gets smaller and the contrast higher. For a silicon wire (about 500 x 220 nm) the results are estimates only. No comparison with a full-vectorial solver is made in this repository yet; it is on the roadmap.
- Dispersion is a second derivative of n_eff, so it is much more sensitive to approximation error than n_eff itself.

---

## Roadmap

- Directional coupler: supermodes, coupling length, and a tolerance study; then two-photon interference versus fabrication error.
- Ring resonator using the group index.
- A propagation-loss model: substrate leakage and sidewall roughness.
- Independent MATLAB/Octave implementation of the mode solver as a cross-check.
- Compare against a full-vectorial open-source mode solver, including the silicon wire case.

---

## Author and development notes

Written by Karim Fakhfakh ([@KarimFakhfakh](https://github.com/KarimFakhfakh)) as a learning and portfolio project. The code was developed with AI assistance for design discussion, code review and numerical cross-checks. All results above were reproduced by running the scripts in this repository.

## License

MIT. See [`LICENSE`](LICENSE).# Optical Waveguide Simulation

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
- [Troubleshooting](#troubleshooting)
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

![Grid convergence](Scripts/figures/te0_figure2.png)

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

![EIM versus the 2D scalar solver](Scripts/figures/eim_figure1.png)

---

## Repository layout

```
Scripts/
    solver.py            1D slab modes (TE/TM), analytic solutions, group index
    eim.py               2D effective-index method and 2D scalar reference solver
    validate.py          validation:  te0 | modes | group | eim | all
    interactive.py       1D explorer with sliders and explanations
    interactive_eim.py   2D explorer
    figures/             saved plots (created by validate.py)
requirements.txt         numpy, scipy, matplotlib
README.md
LICENSE                  MIT
```

---

## Installation and usage

**Requirements:** Python 3.10 or later and `git`. The packages (NumPy, SciPy, Matplotlib; see `requirements.txt`) are installed into a virtual environment inside the project folder, so nothing depends on what is already on your machine and nothing outside the folder is changed.

Pick the section for your terminal. Run every command from the **main folder** (the one containing `requirements.txt`) unless a step says `cd Scripts`.

### If you're on Ubuntu terminal

```bash
# 1. get the code
git clone https://github.com/KarimFakhfakh/Optical-Waveguide-Simulation.git
cd Optical-Waveguide-Simulation

# 2. create the environment and install the packages (main folder)
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt

# 3. test the installation (no window opens)
cd Scripts
MPLBACKEND=Agg python validate.py te0
```

On Ubuntu or Debian, if `python3 -m venv` fails with "ensurepip is not available", run `sudo apt install python3-venv` first.

Later, in a new terminal, activate the environment again with `source venv/bin/activate` (from the main folder) before running anything.

Run the checks (from `Scripts/`):

```bash
python validate.py te0          # TE0 vs exact solution, grid convergence
python validate.py modes        # all TE/TM modes vs the analytic equation
python validate.py group        # group index, three methods
python validate.py eim          # EIM vs the 2D scalar reference
```

Explore interactively (needs a graphical window; on WSL use Windows 11 with WSLg):

```bash
python interactive.py
python interactive_eim.py
```

### If you're on Windows PowerShell

On Windows, use `py` (not `python3`) and backslashes. `source` does not exist in PowerShell. The commands below call the environment's Python directly, so you never need to activate it and script permissions are not an issue.

```powershell
# 1. get the code
git clone https://github.com/KarimFakhfakh/Optical-Waveguide-Simulation.git
cd Optical-Waveguide-Simulation

# 2. create the environment and install the packages (main folder)
py -m venv venv
venv\Scripts\python.exe -m pip install -r requirements.txt

# 3. test the installation (no window opens)
cd Scripts
$env:MPLBACKEND="Agg"
..\venv\Scripts\python.exe validate.py te0
```

Run the checks (from `Scripts\`):

```powershell
python3 Scripts/validate.py te0
python3 Scripts/validate.py modes
python3 Scripts/validate.py group
python3 Scripts/validate.py eim

python3 Scripts/interactive.py
python3 Scripts/interactive_eim.py
```

Explore interactively (clear the setting from step 3 first so that windows can open):

```powershell
Remove-Item Env:MPLBACKEND
..\venv\Scripts\python.exe interactive.py
..\venv\Scripts\python.exe interactive_eim.py
```

No git? On the repository page choose Code, then Download ZIP, extract it, and open the terminal in the extracted folder instead of the `git clone` step. Python is missing on Windows? Install it from python.org and tick "Add python.exe to PATH".

### Check that it works

Step 3 takes a few seconds. Its output must start with:

```
--- A. TE0 analytical validation ---
V = 1.55684071   analytic n_eff = 1.48233894   numerical = 1.48233871   diff = 2.367e-07
```

and two PNG files (`te0_figure1.png`, `te0_figure2.png`) are written to `Scripts/figures/`. If the numbers match, the installation is correct. The warning "FigureCanvasAgg is non-interactive" is expected here.

---

## Troubleshooting

**The plot window opens but stays blank (WSL on Windows).** The window appears, with the Linux icon, but no graph is drawn. This is a graphics problem in WSLg, not a problem in the code. Try, in this order:

1. Update WSL. In **PowerShell on Windows** (not Ubuntu) run `wsl --update`, then `wsl --shutdown`, and reopen Ubuntu. This fixed it in testing.
2. Use software rendering: `export LIBGL_ALWAYS_SOFTWARE=1`, then run the script again.
3. Use the Tk backend: `sudo apt install python3-tk`, then `MPLBACKEND=TkAgg python interactive.py`.

**No display available, or you only want the images.** `validate.py` saves its plots without needing a window:

```bash
MPLBACKEND=Agg python validate.py te0
```

The PNG files are written to `Scripts/figures/`. The warning "FigureCanvasAgg is non-interactive" is expected in this mode.

**`ModuleNotFoundError: No module named 'numpy'`.** The virtual environment is not active. Run `source venv/bin/activate` from the repository root and try again.

---

## Method in brief

**Slab modes.** For a TE mode the field E_y satisfies d^2E/dx^2 + [k0^2 n(x)^2 - beta^2] E = 0, with E and dE/dx continuous. Central finite differences turn this into a symmetric tridiagonal eigenproblem for beta^2. This is the same mathematics as bound states in a finite potential well. For TM modes the equation is d/dx[(1/n^2) dH/dx] + [k0^2 - beta^2/n^2] H = 0, discretised in flux form with 1/n^2 evaluated between grid nodes so that the interface condition holds exactly.

**Interfaces.** Setting the nodes on an interface to the average of n^2 on both sides gives second-order convergence; assigning them to the core gives first order. The grid is chosen so that the interface falls on a node.

**Effective index method.** Solve a vertical slab to get the effective index of the core column (and of the outer region), then solve a lateral slab using those indices. Quasi-TE modes use the TE equation in the vertical slab and the TM equation in the lateral slab, and the reverse for quasi-TM.

---

## Limitations

- No propagation loss, bend loss or radiation modes; no vector or hybrid modes
- The simulation box must be several decay lengths (a / wv) wide. Modes close to cutoff decay slowly, and their n_eff is wrong if the box is too small; the validation skips those points and reports how many.
- EIM is approximate at high index contrast (see the table above). For 500 x 220 nm silicon it gives n_eff = 2.49 and n_g = 3.90 (constant indices), against full-vectorial values of about 2.447 and 4.19 [add citation].
- Dispersion is a second derivative of n_eff, so it is much more sensitive to approximation error than n_eff itself.

---

## Roadmap

- Directional coupler: supermodes, coupling length, and a tolerance study; then two-photon interference versus fabrication error
- Ring resonator using the group index
- A propagation-loss model: substrate leakage and sidewall roughness
- Independent MATLAB/Octave implementation of the mode solver as a cross-check
- Compare against a full-vectorial open-source mode solver

---

## Author and development notes

Written by Karim Fakhfakh ([@KarimFakhfakh](https://github.com/KarimFakhfakh)) as a learning and portfolio project. The code was developed with AI assistance for design discussion, code review and numerical cross-checks. All results above were reproduced by running the scripts in this repository.

## License

MIT. See [`LICENSE`](LICENSE).
