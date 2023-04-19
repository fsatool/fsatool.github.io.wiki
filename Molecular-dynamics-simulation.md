# Molecular dynamics simulation

The following parameters in the sim namelist are for a standard MD simulation.
```
&sim
    icuda=1, igb=1, igbsa=1, saltcon=0.1    ! same definitions as before
    lagfreq=5.0                         ! collision frequency in Langevin dynamics (ps-1), default 2.0
    taut=1.0                            ! relaxation time (ps) in temperature coupling, default 1.0
    taup=1.0                            ! relaxation time (ps) in pressure coupling (only valid for ipb=2), default 1.0
    kelvin0=300.0                       ! simulation temperature (Kelvin)
    iseed=0                             ! specify a random seed for the generation of the velocities of atoms
                                        ! iseed=0	: directly copy the velocities from the restart file
					! iseed>0	: set the random seed by the iseed value
					! iseed<0	: set the random seed by the system clock time
    maxstep=100		                ! total simulation steps
    printcvstep=100		        ! time steps to write out the time, replica index, trajectory index,
					! potential energy and collective variables
    savetrajstep=100	                ! time steps to save the Cartesian coordinates of atoms
    deltatime=0.001		        ! time step size to update the coordinates and velocities of atoms (ps)
    ishake=1			        ! bond constraint parameter
					! ishake=0 : no constraints (default)
					! ishake=1 : constrain all the bonds involving the hydrogens
    task=""			        ! optional parameter, specify the enhanced sampling method
					! task=""		: no enhanced sampling (default)
					! task="flood"	: enhanced sampling with a biasing potential
                                        ! task="temd"	: modified REMD
                                        ! task="smd"	: steered molecular dynamics
/
```
The execute command for molecular dynamics simulation is similar to that in the structure optimization, except the argument "-r" for the restart file.
```
mpirun -n 4 fsatool sim -i ala.in -p ala.top -r ala.rst
```
Here 4 is the number of the replicas. The simulation can also be carried out on both CPU and GPU device. We strongly suggest the latter because of its good performance on large systems.
To calculate some collective variables in the simulation, users must provide the definitions of the collective variables by one or more fsacolvar namelists in the same input file with the sim namelist. For example
```
&fsacolvar
    cv_type='DIHEDRAL'               ! collective variable type (four-atom torsional angle)
    cv_i=5, 7, 9, 15                 ! involved atoms
    cv_min=-3.142, cv_max=3.142	     ! collective variable range
			             ! optional, only required when task="flood" in the sim namelist
/
```
More definitions of the collective variables are presented in the main document.

For convenience in the following analysis work, FSATOOL does not save the trajectory data by the replica indices but the indices of the temperature levels. In the simulation, at every printcvstep steps, the instant information of all the replicas (time, replica index, trajectory index, potential energy and collective variables) are arranged and recorded in a set of ASCII trajectory files in the "procinfo" directory, like "levelinfo_0.txt", "levelinfo_1.txt" and so on (0 and 1 are the indices of the temperature levels). It must be noted that the number of the trajectory files (temperature levels) only equals the number of replicas (processes) in a standard REMD1 or ABMD2 simulation, not in a modified REMD3 or mixing REMD4.

The format of an ASCII trajectory file is as follows.
```
! time(ns), replica index, trajectory index, potential (kcal/mol), collective variable values
       0.020   0    1      -275.953   1.542   6.236   38.880
       0.040   0    1      -272.800   1.654   5.245   38.691
       0.060   0    1      -260.923   2.528   5.106   31.185
       0.080   0    1      -267.248   3.963   5.894   28.416
       0.100   0    1      -258.260   4.799   6.399   29.267
```
In a REMD simulation, a replica’s trajectory is continuous unless its temperature is changed. So, the "trajectory index" here indicates the index of the short continuous trajectory that a replica belongs to at the time. This information is required for the Markov state model analysis.

And at every savetrajstep steps, the Cartesian coordinates of atoms of all replicas are arranged and saved to a set of NETCDF trajectory files like "leveltraj_0.nc", "leveltraj_1.nc" in the same directory (0 and 1 are also the indices of the temperature levels). The velocities are saved to a unique restart file for each replica, like "restart_0.rst"," restart _1.nc" simultaneously (0 and 1 are the indices of the replicas).
