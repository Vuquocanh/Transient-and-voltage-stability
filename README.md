# Transient and voltage stability

Python code for Assignment 2 of DTU course 46711 *Stability and Control in Electrical Power Systems* (2026):
(rotor angle) transient stability and voltage stability. The assignment text is in
[46711_Assignment_2_2026.pdf](46711_Assignment_2_2026.pdf).

## Files

| Script | Question | Content | Figures saved |
| --- | --- | --- | --- |
| [assignment 2_part 1.py](assignment%202_part%201.py) | 1 | Pre-fault operating point, P-δ curves, equal-area criterion, swing equation simulation, critical clearing time (analytic, simulation, energy integral), ideal excitation system (1.3.3) | `p_delta_curves.png`, `equal_area_criterion.png`, `rotor_angle_200ms.png`, `critical_clearing_time.png`, `critical_clearing_time_avr.png` |
| [assignment 2_part 2.1.py](assignment%202_part%202.1.py) | 2.1 | P-V curves of a lossless line, maximum power and critical voltage, locus of critical points, operating points for given load impedances, effect of AVR / OXL / line losses (2.1.6) | `PV_curves_2_1_2.png`, `PV_curves_2_1_6.png` |
| [assignment 2_part 2.2.py](assignment%202_part%202.2.py) | 2.2 | Newton-Raphson power flow for a two-bus system with a PQ load, P-V curves, measures to supply the non-converging load, lossy line with a PV sending end, its maximum power and P-δ curves | `PV_curves.png`, `P_delta_curves_q2_2.png` |

## Setup

Requires Python 3 (tested with Python 3.13, numpy 2.4, scipy 1.18, matplotlib 3.10).

```bash
pip install -r requirements.txt
```

## Usage

Run each script from the repository folder:

```bash
python "assignment 2_part 1.py"
python "assignment 2_part 2.1.py"
python "assignment 2_part 2.2.py"
```

Numerical results are printed to the console and the figures are saved as PNG files (300 dpi) in the
current folder. `assignment 2_part 1.py` also opens the figures in a window at the end (`plt.show()`).
Each script takes a few seconds at most.
