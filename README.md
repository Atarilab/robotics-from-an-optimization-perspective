# Robotics from an Optimization Perspective

[Read the latest book PDF](robotics-from-an-optimization-perspective.pdf) · [Cite the book](#cite-the-book)

## Find material by chapter

The table follows the current **18-chapter book**. Part I (Chapters 1–8) develops the foundations; Part II (Chapters 9–18) develops contact and simulation models, optimal control, reinforcement learning, imitation learning, and their application to contact-rich robotics. Lecture numbers refer to the existing **2026–2027 decks** and are unchanged by this book reorganization. The [machine-readable chapter index](book-chapters.json) uses the same chapter titles and lecture mapping.

| Book chapter | Current chapter title | Corresponding lecture(s) | Companion code |
| --- | --- | --- | --- |
| 1 | Introduction to Modern Robotics | L1 — Introduction | Notebooks not yet available |
| 2 | Configuration Space | L2 — Configuration Space | Notebooks not yet available |
| 3 | Rigid-Body Motion | L3 — Rigid-Body Motion | [Notebooks and examples](chapters/03-rigid-body-motion/) |
| 4 | Robot Kinematics | L4 — Forward, Velocity, and Inverse Kinematics | [Notebooks and examples](chapters/04-robot-kinematics/) |
| 5 | Robot Dynamics | L5 — Robot Dynamics | [Notebooks and examples](chapters/05-dynamics/) |
| 6 | Motion Planning | L7 — Motion Planning | Notebooks not yet available |
| 7 | Robot Control | L6 — IK/ID as quadratic programs; L8 — Robot Control | Notebooks not yet available |
| 8 | Perception and State Estimation | L10 — Perception and State Estimation | Notebooks not yet available |
| 9 | Collision Detection and Contact Geometry | Not yet prepared | Notebooks not yet available |
| 10 | Rigid Contact and Complementarity | Not yet prepared | Notebooks not yet available |
| 11 | Compliant Contact Models | Not yet prepared | Notebooks not yet available |
| 12 | Deformable Objects and Finite-Element Methods | Not yet prepared | Notebooks not yet available |
| 13 | Differentiable Simulation and World Models | Not yet prepared | Notebooks not yet available |
| 14 | Optimal Control | L9 — Optimal Control | Notebooks not yet available |
| 15 | Reinforcement Learning | Not yet prepared | Notebooks not yet available |
| 16 | Imitation Learning | Not yet prepared | Notebooks not yet available |
| 17 | Contact Planning, Control, and Learning | Not yet prepared | Notebooks not yet available |
| 18 | Ethical Questions and Dual Use | Not yet prepared | Notebooks not yet available |

**Chapter 4** combines forward, velocity, acceleration, and inverse kinematics. **Chapter 7** combines control with the former constrained IK/ID chapter, so it corresponds to both L6 and L8. **Chapter 8** includes system identification. **Chapters 11 and 12** separately cover compliant contact and deformable objects / finite-element methods. **Chapter 13** connects differentiable simulation to learned world models. **Optimal Control (14)**, **Reinforcement Learning (15)**, and **Imitation Learning (16)** lead into **Contact Planning, Control, and Learning (17)**, which combines the former contact-planning and contact-learning chapters. “Not yet prepared” refers to a dedicated current lecture deck, not to the availability of the book chapter.

### Appendices

| Appendix | Current book title |
| --- | --- |
| A | Lie Groups and Local Coordinates |
| B | Optimization Foundations and Numerical Methods |
| C | Holonomic and Nonholonomic Constraints |
| D | Calculating Derivatives |
| E | Neural Networks and Backpropagation |

These appendices are included in the book. Separate companion notebooks are not yet available.

## Start with a lecture

- **L3 / Chapter 3:** [Rotation representations](chapters/03-rigid-body-motion/02_rotation_representations.ipynb) · [Screw-motion notebook](chapters/03-rigid-body-motion/01_screw_motion.ipynb) · [Browser GUI](https://htmlpreview.github.io/?https://github.com/Atarilab/robotics-from-an-optimization-perspective/blob/main/chapters/03-rigid-body-motion/screw_motion.html).
- **L4 / Chapter 4:** [Forward kinematics](chapters/04-robot-kinematics/01_planar_arm_and_pinocchio.ipynb) → [Jacobians and accelerations](chapters/04-robot-kinematics/02_jacobians_and_accelerations.ipynb) → [Pinocchio coordinate and acceleration examples](chapters/04-robot-kinematics/03_pinocchio_analytic_jacobians_and_accelerations.ipynb) → [Manipulability](chapters/04-robot-kinematics/04_interactive_manipulability.ipynb) → [Inverse kinematics](chapters/04-robot-kinematics/05_inverse_kinematics.ipynb).
- **L4 interactive demo:** [Velocity and force ellipses](https://htmlpreview.github.io/?https://github.com/Atarilab/robotics-from-an-optimization-perspective/blob/main/chapters/04-robot-kinematics/manipulability.html), with joint-angle sliders; no Python installation required.

- **L5 / Chapter 5:** [Energy and equations of motion](chapters/05-dynamics/01_energy_and_equations_of_motion.ipynb) → [RNEA, CRBA, and ABA](chapters/05-dynamics/02_rnea_crba_aba_sliding_stages.ipynb) → [RNEA terms and timing](chapters/05-dynamics/03_rnea_components_and_timing.ipynb) → [Pinocchio loads and a floating body](chapters/05-dynamics/04_pinocchio_loads_and_floating_body.ipynb). The [L5 index](chapters/05-dynamics/README.md) maps the examples to slide numbers and topics.

### L4 slide-to-notebook map

Numbering follows the **47-slide deck revised on 1 December 2026**. Titles identify the topic if the slides are reordered later.

| Slide(s) | Topic | Material |
| --- | --- | --- |
| 12 | Robot descriptions: DH, PoE, and URDF | [Planar arm and Pinocchio](chapters/04-robot-kinematics/01_planar_arm_and_pinocchio.ipynb) |
| 24 | Analytic Jacobians | [Pinocchio analytic Jacobians](chapters/04-robot-kinematics/03_pinocchio_analytic_jacobians_and_accelerations.ipynb#analytic-jacobians) |
| 26 | Spatial acceleration | [Pinocchio acceleration examples](chapters/04-robot-kinematics/03_pinocchio_analytic_jacobians_and_accelerations.ipynb#accelerations) |
| 27 | Constant joint speed and centripetal acceleration | [Jacobians and accelerations](chapters/04-robot-kinematics/02_jacobians_and_accelerations.ipynb) |
| 30 | Manipulability: geometry and measures | [Browser GUI](https://htmlpreview.github.io/?https://github.com/Atarilab/robotics-from-an-optimization-perspective/blob/main/chapters/04-robot-kinematics/manipulability.html) · [Notebook](chapters/04-robot-kinematics/04_interactive_manipulability.ipynb) |
| 32 | Velocity and force capability | [Browser GUI](https://htmlpreview.github.io/?https://github.com/Atarilab/robotics-from-an-optimization-perspective/blob/main/chapters/04-robot-kinematics/manipulability.html) · [Notebook](chapters/04-robot-kinematics/04_interactive_manipulability.ipynb) |
| 37, 41 | Newton IK and the finite pose-error Jacobian | [Inverse kinematics](chapters/04-robot-kinematics/05_inverse_kinematics.ipynb) |

## Run the notebooks

Use Python 3.10–3.13 in an isolated environment. The examples were executed with Python 3.13, NumPy 2.3.5, and Pinocchio 3.9.0.

```bash
git clone https://github.com/Atarilab/robotics-from-an-optimization-perspective.git
cd robotics-from-an-optimization-perspective
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-kinematics.txt
jupyter lab
```

On Windows activate with `.venv\Scripts\activate`. For L5, `requirements-dynamics.txt` uses the same dependency set as L4. For L3 alone, install `requirements.txt`; Pinocchio is not required. Its pip distribution is named **pin**, while the Python import is `pinocchio`.

Open the chapter notebook and select **Run All Cells**. Each L4 and L5 notebook contains a complete example, numerical checks, and plots; no meshes, private files, or robot assets are needed. The L3 screw-motion notebook generates a self-contained HTML GUI that can be opened offline. The rotation-representation notebook has saved figures and an interactive Jupyter viewer. GitHub's preview displays saved notebook outputs but does not run code.

## Repository structure

```text
book-chapters.json
robotics-from-an-optimization-perspective.pdf
chapters/
  README.md
  03-rigid-body-motion/
    README.md
    01_screw_motion.ipynb
    02_rotation_representations.ipynb
    screw_motion.html
  04-robot-kinematics/
    README.md
    01_planar_arm_and_pinocchio.ipynb
    02_jacobians_and_accelerations.ipynb
    03_pinocchio_analytic_jacobians_and_accelerations.ipynb
    04_interactive_manipulability.ipynb
    05_inverse_kinematics.ipynb
    manipulability.html
  05-dynamics/
    README.md
    01_energy_and_equations_of_motion.ipynb
    02_rnea_crba_aba_sliding_stages.ipynb
    03_rnea_components_and_timing.ipynb
    04_pinocchio_loads_and_floating_body.ipynb
requirements.txt
requirements-kinematics.txt
requirements-dynamics.txt
```

The old `04-forward-kinematics`, `05-velocity-kinematics`, and `06-inverse-kinematics` folders contain compatibility links to Chapter 4. They preserve URLs in previously distributed slides and PDFs. New material uses the current chapter directory. The root-level L3 files are also compatibility links.

## Implementation details

The book develops the theory independently of software. The [companion implementation guide](IMPLEMENTATION.md) records Pinocchio API calls, frame and storage conventions, dynamics checks, and links to the executable examples.

## Conventions

- `T_ab` maps coordinates from frame `b` to frame `a`; frames are right-handed. The world frame is fixed and inertial; body/tool frames move with the robot.
- Twists use `(v, omega)`, linear components first. Wrenches use `(force, moment)`.
- `v` denotes generalized velocity, $v_{\mathrm{task}}$ task-space velocity, and `u` a control input at a stated interface. Twist subscripts are `b`, `s`, and `lwa`.
- Hat/vee connect vector coordinates and Lie-algebra matrices.
- `M(q)` is reserved for the mass matrix, `N` for a null-space projector, `Z` for a null-space basis, and `eta` for a quaternion.
- Each example states units, reference origins, frames, and quaternion ordering. Use manifold integration when configuration storage and tangent coordinates differ.

## Add material for a chapter

1. Use the current number, title, and directory in [book-chapters.json](book-chapters.json). Create the directory when its first example is ready.
2. Add a short `README.md` with notebook descriptions, lecture references, prerequisites, and run instructions.
3. Number notebooks in teaching order and make each runnable from top to bottom, with numerical checks and plots where useful.
4. Put necessary model files in the chapter's `assets/` folder and credit external sources and licenses. Prefer small, self-contained examples.
5. Update the chapter index, availability, lecture map, and links together. Keep a compatibility link when moving a previously published notebook or GUI.
6. Run changed executable cells from a fresh kernel. Keep compact illustrative outputs; do not commit environments, checkpoints, private datasets, or large generated files.

## Cite the book

If you use the book or its companion materials, please cite:

> Khadiv, M. (2026). *Robotics from an Optimization Perspective: From Foundations to Contact-rich Systems*. Version dated 10 December 2026.

[Read the book](robotics-from-an-optimization-perspective.pdf) · [Download BibTeX](CITATION.bib)

```bibtex
@book{khadiv2026robotics,
  author = {Khadiv, Majid},
  title = {Robotics from an Optimization Perspective: From Foundations to Contact-rich Systems},
  year = {2026},
  note = {Version dated 10 December 2026},
  url = {https://github.com/Atarilab/robotics-from-an-optimization-perspective/blob/main/robotics-from-an-optimization-perspective.pdf}
}
```

GitHub's **Cite this repository** button provides the preferred book citation in APA and BibTeX formats through [`CITATION.cff`](CITATION.cff). The book is updated over time; use the date shown in the version you consulted. For reproducibility, also record the repository commit when citing particular companion-code results.

[ATARI Lab — Applied and Theoretical Aspects of Robot Intelligence](https://www.ce.cit.tum.de/en/aipd/home/), Technical University of Munich.
