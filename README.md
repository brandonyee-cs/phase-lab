# Phase Lab

Interactive, zero-dependency browser simulator for 2D statistical mechanics and dynamical bifurcations.

**Live demo:** [bdyee.com/labs/phase-lab/](https://bdyee.com/labs/phase-lab/)

## Systems

1. **2D XY Model (Berezinskii-Kosterlitz-Thouless Transition)**
   - 96×96 periodic planar spin lattice updated via checkerboard Metropolis sweeps.
   - Live plaquette winding-number detector highlighting `+1` vortices and `-1` antivortices as they bind below $T_{\text{BKT}} \approx 0.893$ and unbind above it.
   - Interactive local heating by dragging on the lattice.

2. **2D Ising Model (Metropolis vs. Wolff Cluster)**
   - 128×128 periodic lattice at arbitrary temperature with live magnetization $|M|$, energy per site, and running susceptibility $\chi$.
   - One-click toggle between single-spin Metropolis and Wolff cluster updates to demonstrate critical slowing down at the Onsager critical point $T_c = 2/\ln(1+\sqrt{2}) \approx 2.269$.

3. **Kuramoto Coupled Oscillators (Synchronization Bifurcation)**
   - 256 phase oscillators with Lorentzian natural frequencies ($\gamma = 0.6$, $K_c = 1.20$) integrated with 4th-order Runge-Kutta.
   - Live order parameter vector $R(t)e^{i\psi(t)}$ plotted directly against the analytical bifurcation branch $\sqrt{1 - K_c/K}$.

## Run locally

Open `index.html` in any modern browser. No build step or dependencies required.
