# Hydrogen diffusion in FCC palladium

The climbing-image nudged elastic band (CI-NEB) calculation gives a **0.1711 eV forward barrier** for hydrogen moving from an octahedral site to a neighboring tetrahedral site. The tetrahedral endpoint lies 0.0609 eV higher, giving a reverse barrier of 0.1103 eV.

![Energy along the hydrogen diffusion path](profile.png)

## Calculation

A 2 x 2 x 2 conventional FCC supercell contains 32 Pd atoms and one H. The VASP calculations used PAW-PBE, a 400 eV cutoff, a 6 x 6 x 6 supercell k-point mesh and five intermediate images. The climbing-image refinement shifts the discrete NEB peak by about 0.55 meV.

## Recheck the result

Group [the path data](plot_profile.csv) by Run. Subtract the first and last E0 values separately from the maximum E0 in each group to recover the forward and reverse barriers in [barriers.csv](barriers.csv). The final CI-NEB maximum projected force is 0.017562 eV/angstrom. See [the force history](band_convergence.csv).

These are electronic energy differences for a single modeled hop. Predicting a diffusion rate would also require a kinetic model and vibrational information.
