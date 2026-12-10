# Photonic Crystal Waveguide — Interactive Step-by-Step Simulation

**Live demo:** https://a-kabir-r.github.io/Photonic-Crystal/

An interactive explainer for the EEE-4200 project *"A Study on Efficient Light Transportation Using 2D Photonic Crystal Waveguides for Photonic Integrated Circuit Applications."*

Every picture is a **3D model of the chip** (polysilicon, oxide and silicon layers in true proportion) that you can rotate and zoom. Light waves are solved live in your browser with a 2D FDTD (finite-difference time-domain) solver and drawn as moving ripples on the chip's surface. 3D rendering uses [three.js](https://threejs.org).

## The 12 steps
1. **Big picture:** why optical chips need light paths that can turn corners (PICs, optical comms, sensors, HAMR).
2. **The chip (3D model):** polysilicon (245 nm) on oxide (1224 nm) on silicon; a = 612 nm, r = 263 nm; taper 10 µm → 0.848 µm.
3. **Plain silicon:** light spreads in every direction.
4. **Add air holes:** a photonic crystal traps the light.
5. **Bandgap:** a frequency slider plus a design calculator (a = 0.395 λ, r = 0.43 a).
6. **Remove one row:** line-defect waveguide with a live transmission meter (T = P_out / P_c).
7. **Taper and monitors:** mode source, four power monitors, and where the light goes (coupling × transmission).
8. **Their workflow:** design → waveguide → taper → calibration → bends → measurement.
9. **Bends:** 30°, 45°, 60°, sharp 90°, and 2×45°, with the report's explanation for each.
10. **Results:** all seven Lumerical configurations.
11. **Summary:** target, method, recommendations, future work.
12. **Quiz:** seven questions for viva or presentation practice.

## Key finding
Straight and gentle bends (0°–45°) transmit about 67–78% of the light, and sharp 60°/90° bends only 21–39%. A 90° turn built from **two 45° bends** recovers about 60%.

## Notes on the model
The browser simulation is a simplified 2D TE model (ε = 11.56, r = 0.43a, ~12 cells per lattice constant). It shows spreading, blocking, guiding and bending of light. Bend losses in the real 245 nm slab also include light leaking out of the top and bottom, which needs a 3D model, so the bend efficiencies shown are the project's Lumerical results.

## Run locally
Open `index.html` in any modern browser. There is no build step.
