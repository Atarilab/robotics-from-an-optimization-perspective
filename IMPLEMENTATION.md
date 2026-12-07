# Companion implementation guide

The book develops geometry, mechanics, and algorithms independently of software. These optional examples use **Pinocchio** to evaluate rigid-body kinematics and dynamics. This guide records the software conventions and practical details separately from the derivations in the book.

The existing notebooks were tested with Pinocchio 3.9.0. Installation and kernel instructions are in [Run the notebooks](README.md#run-the-notebooks). API details can vary between versions and language bindings; the links below point to the official documentation. The theoretical references are [Solà, Deray, and Atchuthan](https://arxiv.org/abs/1812.01537), [Featherstone](https://doi.org/10.1007/978-1-4899-7560-7), and the original sources cited in the book.

| Book topic | Executable examples |
| --- | --- |
| Chapter 3: rotations and screw motion | [Rotation representations](chapters/03-rigid-body-motion/02_rotation_representations.ipynb), [screw motion](chapters/03-rigid-body-motion/01_screw_motion.ipynb) (these geometry examples do not require Pinocchio) |
| Chapter 4: forward kinematics | [Planar arm and Pinocchio](chapters/04-robot-kinematics/01_planar_arm_and_pinocchio.ipynb) |
| Chapter 4: velocities and accelerations | [Jacobians and accelerations](chapters/04-robot-kinematics/02_jacobians_and_accelerations.ipynb), [analytic Jacobians and acceleration APIs](chapters/04-robot-kinematics/03_pinocchio_analytic_jacobians_and_accelerations.ipynb) |
| Chapter 4: finite pose errors | [Inverse kinematics](chapters/04-robot-kinematics/05_inverse_kinematics.ipynb) |
| Chapter 5: energy and recursive dynamics | [Energy and equations of motion](chapters/05-dynamics/01_energy_and_equations_of_motion.ipynb), [RNEA, CRBA, and ABA](chapters/05-dynamics/02_rnea_crba_aba_sliding_stages.ipynb) |
| Chapter 5: dynamics coefficients and loads | [RNEA terms and timing](chapters/05-dynamics/03_rnea_components_and_timing.ipynb), [loads and a floating body](chapters/05-dynamics/04_pinocchio_loads_and_floating_body.ipynb) |

## Poses and coordinate conventions

`T_ab` maps coordinates from frame `b` to frame `a`. The world is fixed and inertial; the body frame moves with the body. `pin.SE3` stores a rotation and translation, and its multiplication composes transformations.

The book and Pinocchio use **linear-first** motion coordinates `(v, omega)` and force-first wrench coordinates `(force, moment)`. Matching axes and reference origins are still necessary. When importing an angular-first convention, the same block permutation must be applied to twists, wrenches, Jacobian rows, and both rows and columns of spatial inertia matrices. Permuting both a twist and its dual wrench preserves their power pairing.

The book displays scalar-first quaternions `(w, x, y, z)`. Pinocchio's free-flyer configuration stores `(p_x, p_y, p_z, x, y, z, w)`; its six tangent components contain local linear velocity followed by local angular velocity. A pose represented by seven numbers has six tangent degrees of freedom. Scalar-first and scalar-last quaternion arrays therefore require an explicit conversion at this boundary.

For existing `pin.SE3` objects, a camera chain and body-coordinate pose correction can be evaluated as follows:

```python
T_to = T_st.inverse() * T_sc * T_co
p_s = T_sc.act(p_c)

error = pin.log6(T.inverse() * T_desired)
angular_error = error.angular
linear_error = error.linear
T_next = T * pin.exp6(alpha * error.vector)
```

Here `alpha` scales the correction and is usually between zero and one. The linear part of `log6` generally differs from the relative transform's translation. The exponential couples rotation and translation.

For a complete robot model, `pin.integrate(model, q, delta)` applies a tangent increment to the product configuration manifold; `pin.difference(model, q0, q1)` returns a local tangent displacement under the model's conventions. A time step uses `delta = dt * v`. Raw quaternion addition or subtraction is not a substitute. Configuration derivatives have `model.nv` tangent columns even when `model.nq != model.nv`.

Official references: [SE(3) and motion cheat sheet](https://raw.githubusercontent.com/stack-of-tasks/pinocchio/master/doc/pinocchio_cheat_sheet.pdf), [free-flyer documentation](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/structpinocchio_1_1JointModelFreeFlyerTpl.html), [reference-frame definitions](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/group__pinocchio__multibody.html).

## Jacobians and accelerations

For `T = T_sb = (R, p)`, the three reference-frame options describe the same physical rigid motion with different expressing axes and reference origins:

| Pinocchio option | Book symbol | Axes | Reference origin | Linear velocity block |
| --- | --- | --- | --- | --- |
| `LOCAL` | body twist / `J_b` | body | body origin | `R.T @ p_dot` |
| `WORLD` | space twist / `J_s` | world | world origin | `p_dot - cross(omega_s, p)` |
| `LOCAL_WORLD_ALIGNED` | local world-aligned twist / `J_lwa` | world | body origin | `p_dot` |

`LOCAL` does not mean that the body's physical motion is measured relative to itself. It expresses motion relative to the world using current body axes. The translational rows of `J_lwa` give the world-position Jacobian of the selected frame origin.

Joint Jacobians and frame placements must be updated before retrieving a frame Jacobian. For acceleration queries, `pin.forwardKinematics(model, data, q, v, a)` supplies the required second-order kinematics, followed by the appropriate frame-placement updates. The executable notebook demonstrates the complete call order.

`getFrameAcceleration` returns a spatial acceleration. `getFrameClassicalAcceleration` returns classical acceleration, whose linear part includes the transport term. In body coordinates, that term is `cross(omega_b, v_b)`. With `LOCAL_WORLD_ALIGNED`, the classical linear block is the tool-origin acceleration `p_ddot` in world axes. The `WORLD` spatial result instead matches the derivative of the space twist. Setting generalized acceleration to zero isolates the velocity-dependent bias but does not erase this distinction.

The notebooks compare `J @ v` with frame velocity and finite differences, and classical acceleration with a finite difference of point velocity. Perturbations use manifold integration for non-Euclidean joint models.

For pose IK with `E_b = T.inverse() * T_desired`, the exact residual Jacobian is implemented as

```python
J_res = -pin.Jlog6(E_b.inverse()) @ J_b
```

This is the derivative of the logarithmic residual, not the body velocity Jacobian itself. Near zero error, `J_res` approaches `-J_b`. The [IK notebook](chapters/04-robot-kinematics/05_inverse_kinematics.ipynb) checks the finite-error derivative.

Official references: [frame algorithms](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/frames_8hpp_source.html), [inverse-kinematics example](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/md_doc_b_examples_d_inverse_kinematics.html).

## Rigid-body dynamics

`model` stores the tree, joints, placements, and inertial parameters. `data` is mutable working storage. Results that must survive subsequent calls should be copied rather than retained as views into reused storage.

| Call (after `model, data`) | Result without external loads | Purpose |
| --- | --- | --- |
| `rnea(q, v, a)` | `M @ a + h` | inverse dynamics |
| `crba(q)` | `M` | full mass matrix |
| `aba(q, v, tau)` | acceleration | unconstrained forward dynamics |
| `nonLinearEffects(q, v)` | `h` | gravity and velocity bias |
| `computeGeneralizedGravity(q)` | `g` | gravity contribution |

The actual ABA parameter is named `tau`, but it represents a full `nv`-dimensional generalized force. For an underactuated robot, the actuator contribution is `S.T @ tau_actuator`. Optional external loads are handled separately. Ordinary ABA does not enforce contact constraints.

The C++ CRBA contract specifies the upper triangle of the mass matrix; Python bindings may provide a symmetrized result. Completing the lower triangle from the upper triangle avoids depending on that difference. The timing notebook states the operations included in each benchmark; constructing a full matrix is a different task from one inverse- or forward-dynamics evaluation.

Optional per-joint external wrenches are applied **to the robot**, expressed at local joint origins in local joint axes. A force applied away from an origin needs its moment about that origin. With such a load, RNEA returns `M @ a + h - J_ext.T @ F_ext`. Running ABA with that effort and the same loads should recover `a`. A load must not also be included in `h` and counted again on the right-hand side. The [loads notebook](chapters/05-dynamics/04_pinocchio_loads_and_floating_body.ipynb) demonstrates the signs and origin transformations.

Useful consistency checks include symmetry and positive kinetic energy, `rnea(q,v,a) = M @ a + h`, and recovery of `a` by ABA from RNEA's output with matching model and load data. These check computation, not the accuracy of identified physical parameters.

Additional interfaces include:

- `ccrba` for centroidal composite quantities, including the centroidal momentum matrix; `computeCentroidalMomentum` for total momentum about the center of mass.
- `computeRNEADerivatives` and `computeABADerivatives` for dynamics sensitivities. Derivatives with respect to configuration use tangent increments. With fixed load inputs, the acceleration derivative of inverse dynamics is `M`, and the generalized-force derivative of unconstrained forward dynamics is `M^{-1}`.
- `constraintDynamics` for acceleration dynamics with specified rigid constraints and `impulseDynamics` for an impact velocity jump. These require constraint models, associated workspaces, and the relevant initialization; they are not interchangeable with ordinary ABA.

Official reference: [Pinocchio algorithm documentation](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/namespacepinocchio.html). The RNEA, CRBA, and ABA theory is developed in Chapters 5–7 of Featherstone's *Rigid Body Dynamics Algorithms*. Centroidal theory is developed by [Orin, Goswami, and Lee](https://doi.org/10.1007/s10514-013-9341-4).

## Coefficients for optimization and identification

For a position-task QP, the translational rows of `LOCAL_WORLD_ALIGNED` supply `J_p`. Second-order forward kinematics with zero generalized acceleration supplies the drift: the **classical** linear acceleration gives `J_p_dot @ v`. The spatial linear block would be a different quantity. CRBA supplies `M`; `nonLinearEffects`, or RNEA at zero acceleration without loads, supplies `h`. Constraint Jacobians and their drift must use matching axes and origins.

Known loads enter the right-hand side of dynamics, while unknown reactions enter decision-variable columns. The optimization chooses commands; the dynamics library only evaluates the model. [qpsolvers](https://github.com/qpsolvers/qpsolvers) provides QP backends, while [Pink](https://github.com/pink-kinematics/pink) and [Mink](https://github.com/kevinzakka/mink) implement differential IK in different software environments. No dedicated Chapter 7 QP notebook is currently included; the Chapter 4 and 5 notebooks above demonstrate the coefficient calculations.

For inertial identification, `computeJointTorqueRegressor` evaluates `Y`, and each link inertia's `toDynamicParameters()` supplies its parameter vector in Pinocchio's ordering. Parameters must be stacked in the model's body and inertia-entry order. The book's displayed parameter vector is a mathematical convention, not a guarantee of matching API order. A check is `Y @ beta = rnea(q, v, a)` with the same gravity, external loads, and friction assumptions. Physical consistency and identifiability still require the methods of Atkeson, Wensing, and the other original sources discussed in the book. A dedicated identification notebook is not yet included.

Official reference: [torque regressor definitions](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/regressor_8hpp_source.html).
