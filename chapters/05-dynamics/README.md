# Chapter 5 — Robot Dynamics

Lecture **L5** starts with stationary action and basic mechanics, then develops the robot equations and recursive dynamics algorithms. These four self-contained notebooks connect the hand calculations to Pinocchio.

[All chapters](../README.md) · [Book PDF](../../robotics-from-an-optimization-perspective.pdf)

| Notebook | Worked examples and visualizations | L5 slides |
| --- | --- | --- |
| [1. Energy and equations of motion](01_energy_and_equations_of_motion.ipynb) | Pendulum motion and energy; two-link arm geometry; inertia, velocity bias, and gravity; independent Newton–Euler and Pinocchio checks; posture/rate/acceleration sliders | 5–10 |
| [2. RNEA, CRBA, and ABA](02_rnea_crba_aba_sliding_stages.ipynb) | Two sliding stages; outward motion and inward load propagation; composite inertia; Schur-complement elimination; mass and force sliders | 16–30, especially 20, 24, 26 |
| [3. Dynamics terms from RNEA and timing](03_rnea_components_and_timing.ipynb) | Gravity, bias, inertia-vector products, and mass-matrix columns; comparisons with dedicated Pinocchio routines on chains of different lengths; separate cached and from-scratch timings | 21, 30, 32 |
| [4. Pinocchio loads and a floating body](04_pinocchio_loads_and_floating_body.ipynb) | RNEA/ABA consistency; tool force versus joint-local wrench; free-flyer configuration and tangent velocity; momentum and free-flight integration | 31–33, 37 |

Slide numbers refer to the **41-slide L5 deck dated 6 December 2026**. Topic titles remain the reliable reference if the deck is reordered.

## Run

From the repository root, in an activated virtual environment:

```bash
python -m pip install -r requirements-dynamics.txt
jupyter lab chapters/05-dynamics/
```

Each notebook runs from top to bottom without private assets or external robot files. The models are built with Pinocchio's Python API. The notebooks were executed with Python 3.13, NumPy 2.3.5, and Pinocchio 3.9.0. The Python package is installed as `pin` and imported as `pinocchio`.

GitHub displays saved plots and calculations. Interactive controls in notebooks 1 and 2 require a live Jupyter or VS Code kernel. Their static plots remain readable without widgets. Changes to a slider take effect when it is released.

## Conventions and scope

- World frames are inertial; joint/body frames move with the robot. Spatial motions and forces use linear-first ordering.
- `q` is configuration, `v` generalized velocity, and `a` its time derivative. For the fixed-base revolute/prismatic examples, `v = qdot`; the free-flyer instead has `nq = 7` and `nv = 6`.
- `M` is the mass matrix, `h = c + g` the bias effort, and `u` or `tau` the applied joint effort at the stated interface. RNEA's output and ABA's effort input have `nv` entries; an unactuated free body receives zero generalized effort.
- External wrenches passed to RNEA/ABA use local joint axes and joint origins. The tool-force example explicitly checks both rotation and moment shift.
- The falling body has no ground model. Time integration and contact handling are separate from an instantaneous dynamics computation.

Numerical checks cover analytical mechanics, energy conservation, mass-matrix symmetry/positivity, RNEA/CRBA/ABA agreement, wrench mapping, momentum, and integration convergence. The notebook text explains each check before it appears in code.
