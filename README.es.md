# Potencial efectivo del hidrógeno

[English](README.md) · **Español**

El potencial efectivo del hidrógeno para ℓ = 1 alcanza su mínimo a dos radios de Bohr del núcleo. ¿Qué tan cerca llega una malla de 400 puntos?

[Ver el cálculo y la gráfica](hydrogen_effective_potential.ipynb)

## Resultado

El menor valor de la malla aparece en **x = 2.003509**, frente al valor analítico **x = 2**. La diferencia se debe al espaciado de la malla entre 0.1 y 5. Cerca del origen domina el término centrífugo, lo que dificulta distinguir el mínimo a simple vista.

El notebook incluye la derivación y una comprobación con NumPy. El análisis se limita al potencial efectivo del movimiento radial.

## Ejecución

Desde la carpeta del proyecto, ejecuta

```bash
python -m pip install -r requirements.txt notebook
jupyter notebook hydrogen_effective_potential.ipynb
```
