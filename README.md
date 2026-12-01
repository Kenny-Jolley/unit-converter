# Unit Converter

A simple single-page unit converter, hosted with GitHub Pages:
https://kenny-jolley.github.io/unit-converter/

Currently converts:

- **Energy**: eV, meV, Hartree, Rydberg, J, kJ/mol, kcal/mol, cm⁻¹, K and Hz
- **Pressure**: Pa, kPa, MPa, GPa, bar, kbar, atm, Torr, psi, eV/Å³, Hartree/bohr³, Rydberg/bohr³ and dyn/cm²
- **Length**: Å, bohr, pm, nm, µm, mm, cm, m, km, mil, in, ft, yd and mile
- **Temperature**: K, °C, °F, °R, and thermal energy k_B·T / R·T in eV, meV, Hartree, kJ/mol and kcal/mol
- **Time**: atomic unit, as, fs, ps, ns, µs, ms, s, min, h, day, week and year
- **Force**: eV/Å, meV/Å, Hartree/bohr, Rydberg/bohr, kcal/mol/Å, kJ/mol/Å, kJ/mol/nm, N, nN, pN, dyn and lbf
- **Velocity**: Å/fs, Å/ps, nm/ps, atomic unit, m/s, km/s, cm/s, km/h, mph and fraction of c
- **Mass**: amu (Da), electron mass, proton mass, kDa, kg, g, mg, lb and oz
- **Charge**: e, C, mC, µC, nC, pC, statC, mol e⁻, A·h and mA·h
- **Dipole moment**: debye, e·Å, e·a₀ (atomic unit), e·nm, C·m and statC·cm
- **Density**: g/cm³, kg/m³, kg/L, amu/Å³, amu/nm³, atomic unit, lb/ft³ and lb/in³
- **Number density**: Å⁻³, nm⁻³, bohr⁻³, cm⁻³, m⁻³, mol/L and mmol/L

It also has an **Arrhenius rate** calculator, k = A·exp(−Eₐ/k_BT) with τ = 1/k:

- **Find barrier**: from temperature, time per event τ and attempt frequency A, gives Eₐ = k_BT·ln(A·τ) in eV (and meV, Hartree, kJ/mol, kcal/mol).
- **Find time**: from temperature, barrier Eₐ and A, gives the rate k and τ in units from attoseconds to years.

Constants are from CODATA 2018.

## Adding units

Everything lives in `index.html`. Each unit's `factor` is its size in the base unit (for energy, joules). To add a unit, add a line to the `units` list. Units with a shifted zero, such as °C, also take an `offset` (base = value × factor + offset). To add a new quantity, such as length, add a new entry to the `QUANTITIES` object; it appears as a new tab automatically.
