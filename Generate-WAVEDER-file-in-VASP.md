In VASP calculations use
```
LOPTICS = .TRUE.
```
and increase (**at least x3**) the number of bands
```
NBANDS = XXXX
```
and disable a finite differences derivative of the cell-periodic part of the orbitals
```
LPEAD =.FALSE.
```
Tests show that m* values calculated with `LPEAD =.TRUE.` make no sense.

Eventually you need to check the convergence of calculated m* with respect to `NBANDS`.