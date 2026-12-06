# Chapter 3 — Rigid-Body Motion

Lecture: **L3** · [All chapters](../README.md)

| Notebook | What it covers |
| --- | --- |
| [Rotation representations](02_rotation_representations.ipynb) | Matrices, RPY, angle–axis, rotation vectors, and quaternions; equivalent orientations, gimbal lock, branch cuts, composition, interpolation, and an interactive orientation viewer. |
| [Screw motion](01_screw_motion.ipynb) | Screw-motion GUI: target poses, screw axes, pitch, and velocity decomposition. |

[Launch the screw-motion GUI](https://htmlpreview.github.io/?https://github.com/Atarilab/robotics-from-an-optimization-perspective/blob/main/chapters/03-rigid-body-motion/screw_motion.html).

From the repository root:

```bash
python -m pip install -r requirements.txt
jupyter lab chapters/03-rigid-body-motion/
```

Select **Run All Cells**. Each notebook is self-contained and states frames, units, dependencies, and checks. GitHub displays saved results but does not execute notebooks.

The rotation comparison follows the L3 topic titles rather than fixed slide numbers. It uses scalar-first quaternions, explicit SciPy ordering adapters, and the course roll–pitch–yaw convention. It requires only the base dependencies; Pinocchio and external assets are not needed. Saved figures and numerical checks are visible on GitHub. Its sliders require a live notebook kernel.
