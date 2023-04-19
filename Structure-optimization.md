# Structure optimization

To do a structure optimization for a molecule, a sim namelist with some required parameters must be provided in an input file.
```
&sim
    imin=1			! specify the task for FSATOOL
				! imin=0: molecular dynamics simulation (default)
				! imin=1: structure optimization
				! imin=-1: calculate the individual energy terms for a single structure
    icuda=1			! specify the calculation device
                                ! icuda=0: perform the calculation on CPU (default)
                                ! icuda=1: perform the calculation on GPU

    igb=1			! specify the implicit solvent model
 				! igb=0: vacuum (default)
                                ! igb=1: GBNeck2 model
    saltcon=0.1			! ion concentration in the implicit solvent (M/L), default 0.0
    igbsa=1			! specify the nonpolar solvation model in implicit solvent
                                ! igbsa=0: none
                                ! igbsa=1: pwSASA model

    ipb=1                       ! specify the smooth particle mesh Ewald explicit solvent model
                                ! ipb=0: no explicit solvent model
                                ! ipb=1: explicit solvent model sampling in NVT
                                ! ipb=2: explicit solvent model sampling in NPT
    pressure0=1.0                    ! reference pressure in NPT simulation (bar)
    discut=10.0                 ! distance cutoff (angstrom)
           
    optsdpstep=50		! optimization steps by the steepest descent method
    optmaxstep=100	        ! maximum optimization steps
				! the last optmaxstep–optsdpstep steps is performed by the
				! conjugate gradient method
    printcvstep=10		! time steps to print out the structural information
    drms=0.00001		! stop criterion for the optimization, root-mean-square of the force array
/
```
And the molecule’s topology information and coordinates are in another two independent files. All of them are specified by the arguments in the execute command line. For example, a command like this
```
mpirun -n 1 fsatool sim -i ala.in -p ala.top -c ala.crd
```
It lets FSATOOL 2.0 use one process to do the optimization with the topology file "ala.top", the coordinate file "ala.crd" and the input parameter file "ala.in" (default file name "sim.in"). The optimization only supports one process but it is runnable on both CPU and GPU. Generally, the latter leads to tens to hundreds of times speed up over the former.

After the optimization, FSATOOL generates a restart file "restart_0.rst" in the "procinfo" directory. Besides the coordinates of the atoms, the restart file also contains the initial velocities of atoms that satisfy the Maxwellian distribution.