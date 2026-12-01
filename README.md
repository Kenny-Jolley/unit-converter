# Unit Converter

A simple single-page unit converter, hosted with GitHub Pages:
https://kenny-jolley.github.io/unit-converter/

Currently converts **energy** units: eV, meV, Hartree, Rydberg, J, kJ/mol, kcal/mol, cm⁻¹, K and Hz (CODATA 2018 constants).

## Adding units

Everything lives in `index.html`. Each unit's `factor` is its size in the base unit (for energy, joules). To add a unit, add a line to the `units` list. To add a new quantity, such as length, add a new entry to the `QUANTITIES` object; it appears as a new tab automatically.
