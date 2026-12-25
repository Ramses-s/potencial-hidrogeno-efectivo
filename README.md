# Hydrogen effective potential

**English** · [Español](README.es.md)

For ℓ = 1, the effective potential of hydrogen reaches its minimum two Bohr radii from the nucleus. How close can a 400-point grid get?

[View the calculation and plot](hydrogen_effective_potential.ipynb)

## Result

The lowest sampled potential occurs at **x = 2.003509**, compared with the analytical result **x = 2**. The small difference comes from the grid spacing between 0.1 and 5. The centrifugal term dominates near the origin, making the minimum difficult to see on the plot.

The notebook includes the derivation and a NumPy check. The analysis covers the effective potential for radial motion.

## Run locally

From the project directory, run

```bash
python -m pip install -r requirements.txt notebook
jupyter notebook hydrogen_effective_potential.ipynb
```
