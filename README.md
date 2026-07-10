# Quadcopter Cascade PID: Figure-8 Trajectory Tracking

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![c4dynamics](https://img.shields.io/badge/c4dynamics-official%20use%20case-orange)
![License](https://img.shields.io/badge/License-MIT-green)

**Three-loop cascade PID (200 / 100 / 50 Hz) flying a full nonlinear 12-state quadcopter through an 8 m x 4 m figure-8, published as an official use-case example in the c4dynamics open-source framework.**

## Published in c4dynamics

This notebook was reviewed and merged into the c4dynamics framework's public documentation as the official **"Quadcopter PID Cascade"** example:

**[c4dynamics.github.io - Quadcopter PID Cascade](https://c4dynamics.github.io/c4dynamics/programs/pid_cascade/quadcopter_pid.html)**

It is built on the framework's `rigidbody` state-vector API and serves as a reference for simulating cascade flight control on your own vehicle parameters. This repository is the development home of that example, and the notebook is fully self-contained: it fetches the published supporting module directly from the c4dynamics repository at runtime, so the code you run is exactly the code that was reviewed and published.

The controller was first developed and validated in MATLAB/Simulink using user-defined function blocks, then ported to Python on the c4dynamics API: the same architecture running on two independent toolchains ([MATLAB/Simulink implementation](https://github.com/usama-k-mech/quadcopter-cascade-pid-MATLAB-Simulink)).

---

## Quick Start

Run in the browser, nothing to install:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/usama-k-mech/quadcopter-cascade-pid-python/blob/main/src/quadcopter_pid.ipynb)

Or locally:

```bash
pip install numpy matplotlib scipy c4dynamics jupyter
jupyter notebook src/quadcopter_pid.ipynb
```

---

## What's Inside

- **Full nonlinear plant**: 12-state Newton-Euler rigid body (FRD body / NED world convention), gyroscopic rotor coupling, per-axis aerodynamic drag, plus-configuration control allocation
- **Three-loop cascade PID** with bandwidth separation: angular rate (200 Hz) -> attitude (100 Hz) -> position (50 Hz), anti-windup on all integrators, filtered derivatives, velocity feedforward on the horizontal axes
- **Three-phase mission**: smooth S-curve takeoff, analytic figure-8 (x = A sin(wt), y = B sin(2wt)), and landing, over a 90 s flight
- Written as a **teaching notebook**: every design decision (why cascade, why these rates, how allocation inverts thrust and torques to rotor speeds) is explained inline with the math

## Results

Published figure-8 phase metrics (8 m x 4 m trajectory, omega = 0.1 rad/s):

| Metric | Value | Context |
|--------|-------|---------|
| RMSE X | 0.199 m | 5.0% of the 4 m X amplitude |
| RMSE Y | 0.383 m | 19.2% of the 2 m Y amplitude; see note below |
| RMSE Z | 0.002 m | 0.14% of altitude; max deviation 2.53 cm |

**Why Y tracks worse than X:** in a Lissajous figure-8, y(t) = B sin(2wt) runs at twice the frequency of x(t) = A sin(wt), demanding four times the acceleration relative to its amplitude. It is the structurally hardest axis for a fixed-gain PID with simple velocity feedforward; the X and Z results confirm the tuning itself is sound. Closing this gap is exactly what motivates the model-based controllers in my companion repositories (exact feedback linearization with full acceleration feedforward, and qLPV-MPC), which bring figure-8 position RMSE down to millimeters on the same class of plant.

---

## Visualizations

| Vehicle model and frames | Control architecture |
|---|---|
| ![Quadcopter Body Frame](src/figures/quad_frame.png) | ![Cascade PID Architecture](src/figures/Cascade_PID.png) |

| Figure-8 reference | Simulation results |
|---|---|
| ![Figure-8 Trajectory](src/figures/Fig_8_Marked.png) | ![Simulation Results](src/figures/simulation_results.png) |

---

## Repository Structure

```
+-- src/quadcopter_pid.ipynb   # the published notebook: model, controller, simulation, results
+-- src/quad_pid_utils.py      # supporting module (plant, cascade PID, trajectory, metrics);
|                              #   the notebook fetches the published copy from the c4dynamics
|                              #   repository at runtime, so it always runs the reviewed version
+-- src/figures/               # architecture and trajectory diagrams
```

## Related Repositories

The plant and controller from this published example are the foundation of a larger GNC portfolio:

- **Feedback linearization + qLPV-MPC**: model-based control on the same trajectory class, millimeter-level RMSE with a DARE stability certificate ([quadrotor-feedback-linearization-lpv-mpc](https://github.com/usama-k-mech/quadrotor-feedback-linearization-lpv-mpc))
- **Closed-loop EKF GNC**: this same plant and controller flown entirely on 12-state EKF estimates, verified statistically consistent (NEES) ([quadrotor-cascade-pid-ekf](https://github.com/usama-k-mech/quadrotor-cascade-pid-ekf))
- **Informed RRT\* + cascade PID**: this controller tracking planned collision-free paths ([quadrotor-rrt-pid](https://github.com/usama-k-mech/quadrotor-rrt-pid))
- **MATLAB/Simulink implementation**: the original version of this controller ([quadcopter-cascade-pid-MATLAB-Simulink](https://github.com/usama-k-mech/quadcopter-cascade-pid-MATLAB-Simulink))

---

## License

MIT license; see [LICENSE](LICENSE). c4dynamics is licensed separately by its maintainers.
