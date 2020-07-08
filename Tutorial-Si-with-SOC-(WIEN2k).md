Here is a master script to run the tutorial:
```
#!/bin/bash

# case name = directory name
case=${PWD##*/}

# change editor settings
EDITOR2=$EDITOR # save settings
export EDITOR=cat # prevent opening files for editing

# initialization
cp /path/to/mstar/test_files/W2k/Si.struct ${case}.struct
init_lapw -b -vxc 13 -rkmax 7 -numk 500

# run SCF without SOC
run_lapw -ec 0.00001 -cc 0.0001
save_lapw -d noSOC

# init SOC
echo -e "0 0 1\n\n\n\nN\n" | init_so_lapw

# run with SOC
run_lapw -ec 0.00001 -cc 0.0001 -so

# increase Emax
sed -i 's/4   -9\.0       5\.0/4   -9.0      10.0/g' ${case}.in1 # Emax=10 Ry for LAPW1
sed -i 's/^-10  1\.9/-10  7.0/g' ${case}.inso # Emax=7 Ry for LAPWSO

# WFs and eigenvalues with increased band range
x lapw1
x lapwso

# fake spin-polarized calculation for optic
rm ${case}.vspup
ln -s ${case}.vsp ${case}.vspup
rm ${case}.vspdn
ln -s ${case}.vsp ${case}.vspdn
ln -s ${case}.vectorso ${case}.vectorsoup

# optics
cp $WIENROOT/SRC_templates/case.inop ${case}.inop # get input file template
sed -i 's/^OFF/ON/g' ${case}.inop # enable writing of momentum matrix elements in *.mommat2*
sed -i 's/^-5\.0 3\.0/-5.0 7.0/g' ${case}.inop # extend Emax = 7 Ry
x optic -so -up

# run mstar
/path/to/mstar/mstar ${case}.mommat2up 1e-5

# reset the editor settings back
export EDITOR=$EDITOR2 
```