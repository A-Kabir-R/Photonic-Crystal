# Photonic Crystal Waveguide — Interactive Step-by-Step Simulation

**Live demo:** https://a-kabir-r.github.io/Photonic-Crystal/

An interactive explainer for the EEE-4200 project *"A Study on Efficient Light Transportation Using 2D Photonic Crystal Waveguides for Photonic Integrated Circuit Applications."*

Every picture is a live 2D FDTD (finite-difference time-domain) wave simulation running in your browser.

## The 9 steps
1. **The chip:** polysilicon (245 nm) on oxide (1224 nm) on silicon; air holes with a = 612 nm, r = 263 nm.
2. **Plain silicon:** light spreads in every direction.
3. **Add air holes:** a photonic crystal traps the light.
4. **Photonic bandgap:** a frequency slider shows which colours are blocked (triangular and square lattices).
5. **Remove one row:** a line-defect waveguide guides the light; live transmission meter.
6. **Taper coupler:** funnelling light into the waveguide (coupling efficiency).
7. **Bends:** 30°, 45°, 60°, sharp 90°, and 90° made from two 45° bends.
8. **Results:** the project's Ansys Lumerical FDTD efficiencies.
9. **Summary:** the target, the method and the findings.

## Key finding
Straight and gentle bends (0°–45°) transmit about 67–78% of the light, and sharp 60°/90° bends only 21–39%. A 90° turn built from **two 45° bends** recovers about 60%.

## Notes on the model
The browser simulation is a simplified 2D TE model (ε = 11.56, r = 0.43a, ~12 cells per lattice constant). It reproduces the trends; exact numbers come from the project's 3D-aware Lumerical simulations, which are shown alongside.

## Run locally
Open `index.html` in any modern browser. There is no build step.
