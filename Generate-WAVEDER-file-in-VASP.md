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
Tests show that m* values calculated with `LPEAD =.TRUE.` are inaccurate, since this option implies a finite difference on a regular k-point grid. It is too sparse for accurate effective mass calculations even at the very high k-mesh density.

Eventually you need to check the convergence of calculated m* with respect to `NBANDS`. Our experience shows that _s-p_ chemical bonds are easier to converge.

It is more difficult to deal with states that have a significant contribution of _d_ electrons, where the error for m* can be ~40%. It is recommended to verify the accuracy using a finite difference for a specific material. In WIEN2k we use an [extended basis set](https://github.com/rubel75/mstar/wiki/Generate-case.mommat2-file-in-WIEN2k) (high-energy local orbitals) to improve masses for _d_ states. Then the m* error drops to 5%. Unfortunately, there is no same option for VASP :(