## Preparing `WAVEDER` with VASP

A two-step workflow is recommended. This approach is not applicable to hybrid-functional calculations.

Use the `_GW` PAW datasets in `POTCAR` for both steps. They are optimized for representing unoccupied states far above the Fermi level and provide a more suitable PAW projector basis for the high-energy empty states entering the intermediate-state sums.

### Step 1: self-consistent calculation

Run a standard self-consistent calculation to generate `CHGCAR`.

```text
LCHARG = .TRUE.
```

Retain the required exchange-correlation, spin-orbit, magnetic, and numerical settings for the system.

### Step 2: non-self-consistent calculation

Copy `CHGCAR` from Step 1 and run a non-self-consistent calculation using a denser k-point mesh and a sufficiently large number of bands.

```text
ICHARG = 11
LCHARG = .FALSE.

LOPTICS = .TRUE.
LPEAD = .FALSE.
NBANDS = 600
```

`NBANDS = 600` is only an example. As an initial estimate, use at least three times the default VASP number of bands and aim to include empty states extending approximately 7 Ry above the Fermi energy.

The intermediate-state sum converges slowly, approximately as the inverse energy separation. The number of bands must therefore be tested for convergence. States with substantial d-electron character can be difficult, or sometimes impossible, to converge accurately. Errors in effective masses for d-dominated bands can reach approximately 40%, and comparison with a finite-difference calculation is recommended for such cases.

`LPEAD = .FALSE.` is required. Tests show that effective masses calculated with `LPEAD = .TRUE.` are inaccurate because this option evaluates derivatives on the regular k-point mesh, which is generally too sparse for accurate effective-mass calculations.

The second calculation must retain the same structure, exchange-correlation functional, spin-orbit settings, magnetic configuration, and other physically relevant settings as the self-consistent calculation.

For WIEN2k calculations involving d states, convergence can be improved using an [extended basis set](https://github.com/rubel75/mstar/wiki/Generate-case.mommat2-file-in-WIEN2k) with additional high-energy local orbitals. VASP does not provide an equivalent option.