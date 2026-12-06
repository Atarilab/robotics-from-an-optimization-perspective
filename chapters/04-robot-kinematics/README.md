# Chapter 4 — Robot Kinematics

Lecture **L4** covers forward kinematics, velocity and acceleration kinematics, and inverse kinematics in this order. These topics are now one book chapter.

[All book chapters](../README.md) · [Book PDF](../../robotics-from-an-optimization-perspective.pdf) · [L4 slide-to-notebook map](../../README.md#l4-slide-to-notebook-map)

| Order | Notebook | Topics | L4 references |
| --- | --- | --- | --- |
| 1 | [Forward kinematics](01_planar_arm_and_pinocchio.ipynb) | Planar 2R geometry, PoE, standard DH, URDF, and Pinocchio frame placements | 5–12 |
| 2 | [Jacobians and accelerations](02_jacobians_and_accelerations.ipynb) | LOCAL/WORLD/LWA conventions, finite-difference checks, acceleration, and singularities | 13–29 |
| 3 | [Pinocchio analytic Jacobians and accelerations](03_pinocchio_analytic_jacobians_and_accelerations.ipynb) | Coordinate-rate conversion, RPY and rotation vectors, spatial/classical accelerations, and a one-link centripetal example | 24, 26–27 |
| 4 | [Interactive manipulability](04_interactive_manipulability.ipynb) | Joint-angle sliders, velocity/force ellipses, singular values of the Jacobian, and singular postures | 30, 32 |
| 5 | [Inverse kinematics](05_inverse_kinematics.ipynb) | Analytic branches, Newton steps, pose errors, damping, and null-space motion | 33–46 |

Slide references follow the 47-slide L4 deck dated 1 December 2026. Use the topic titles if a later revision moves slides.

## Interactive visualization

[Open the velocity and force ellipse GUI](https://htmlpreview.github.io/?https://github.com/Atarilab/robotics-from-an-optimization-perspective/blob/main/chapters/04-robot-kinematics/manipulability.html) without installing Python. For offline use, download [manipulability.html](manipulability.html) and open it in a browser.

## Run

From the repository root:

```bash
python -m pip install -r requirements-kinematics.txt
jupyter lab chapters/04-robot-kinematics/
```

Open a notebook and select **Run All Cells**. Each is self-contained and includes numerical checks and saved plots. The manipulability notebook only needs `requirements.txt`; it does not need Pinocchio. GitHub previews saved outputs and links; live notebook sliders require a local kernel.

Notation matches the book: `v` is generalized velocity, $v_{\mathrm{task}}$ is task-space velocity, and `u` denotes a control input at a stated interface. Twists use linear-first order. The world frame is fixed; body and tool frames move with their bodies.

Chapter 5 continues with [Robot Dynamics](../05-dynamics/), including four worked notebooks. Chapter 6 covers **Motion Planning**; Chapter 7 develops **Robot Control**, including constrained inverse kinematics and dynamics.
