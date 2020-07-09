
INCAR
```
SYSTEM=Si
ISTART=0
ICHARG=2

LOPTICS = T    # compute dipole matrix elements and write them in WAVEDER file
LPEAD = F      # do not use finite difference in k space to get derivative of the cell-periodic part of the orbitals
NBANDS = 180   # more empty bands

ALGO = Normal
EDIFF=1.0E-09

LCHARG = F     # store charge density?
LWAVE = F      # store FWs?

ISMEAR=0; SIGMA=0.01

# SOC
LNONCOLLINEAR = T
NUPDOWN=0
LSORBIT = T
SAXIS =   0 0 1
GGA_COMPAT = F
```

POSCAR
```
Si experimental a0
   5.431
     0.5    0.5    0.0000000000000000
     0.0000000000000000    0.5    0.5
     0.5   0.0000000000000000    0.5
   Si
     2
Direct
  0.0000000000000000  0.0000000000000000  0.0000000000000000
  0.2500000000000000  0.2500000000000000  0.2500000000000000
```

KPOINTS
```
Automatic
 0
Gamma
 7 7 7
 0 0 0
```

POTCAR: PAW_PBE Si 05Jan2001 potential was used from `potpaw_PBE.54/Si/POTCAR`