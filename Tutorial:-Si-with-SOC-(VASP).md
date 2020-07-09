In this tutorial we compute Si effective masses with spin-orbit coupling (SOC) and GGA-PBE XC. The input files are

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
Since this is a small calculation, we can do SCF with a large number of bands in one shot. A more efficient (for large cases) is a 2-step approach: (1) get the SCF charge density with a default number of bands, and then (2) add more bands. See steps 1 and 2 on [VASP Wiki](https://www.vasp.at/wiki/index.php/Bandgap_of_Si_in_GW)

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
Since the conduction band min is not at Gamma, the choice of k point mesh is important. With 7x7x7 you get a k point (#15) very close to the minimum.

POTCAR: PAW_PBE Si 05Jan2001 potential was used from `potpaw_PBE.54/Si/POTCAR`

Once INCAR, POSCAR, KPOINTS, and POTCAR files are in place, we can run VASP calculation (noncollinear mode because of SOC)
```
/path/to/VASP/bin/vasp_ncl
```

Once VASP calculation is dine, execute `mstar`
```
~/mstar/mstar WAVEDER 1e-5
```