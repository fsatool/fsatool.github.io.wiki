# Enhanced sampling

In the sim namielist, if task="flood", FSATOOL performs a standard ABMD2, well-tempered ABMD5 or mixing REMD4 simulation. The follow parameters in the flood namelist are for the standard ABMD and well-tempered ABMD simulation.
```
&flood
    ss2cv=1,2			! indices of the collective variables for enhanced sampling
    ssngrid=100,100		! grids on the collective variables
    floodingtime=1.0		! flooding time
    wellkelvin=100.0		! pseudo-temperature in well-tempered ABMD
				! default 0.0 => standard ABMD
/
```
With additional parameters, it does a mixing REMD simulation.
```
&flood
    ss2cv=1,2, ssngrid=100,100, floodingtime=1.0	! same definitions as before
    biasrep=1						! number of biased replicas
    kelvindown=300.0, kelvinup=400.0			! temperature range for REMD replicas 
    exchangestep=10000					! time steps to exchange REMD replicas
/
```
In the simulation, the free energies in the collective variable space at different temperature levels are saved in a set of data files like "surfacedata_0.txt", "surfacedata_1.txt" in the "procinfo" directory (0 and 1 are the indices of the temperature levels). The file format is explained as follows.
```
! dimensions of the collective variable space
     2
! collective variable index, grid number and range
     1    10     2.327    11.127
     2    10     0.009     1.280
! free energy, probability and collective variable values of the bins
   -4.1487    0.4051    2.2910    0.0070
   -3.5642    0.1443    4.5652    0.0070
   -3.8765    0.2628    6.8395    0.0070
   -3.2060    0.1028    9.1137    0.0070
```
For the free energy files of the biased replicas, the probabilities in the second column are replaced by the biasing potential.
If task="temd", FSATOOL performs a standard REMD1 or modified REMD3 simulation. The latter allows a user to do the REMD simulation in a fixed temperature space with a random number of replicas. It works with a temd namelist.
```
&temd
    nkelvin=4				! number of replicas
    kelvindown=200.0, kelvinup=500.0	! temperature range
    exchangestep=100			! exchange time steps between REMD replicas
    montensample=100			! potential energy database size at each
					! temperature level,
					! it is required in a modified REMD
					! 0 (default) => standard REMD
/
```
If task="smd", FSATOOL performs a standard SMD simulation6. It requires the smd namelist.
```
&smd
    smdleadcv=1				! index of the collective variable to do the SMD simulation
    smdrelaxstep=1000			! initial relaxation steps before the formal simulation
    smdspeed=100.0			! pulling speed on the collective variable space (cv_unit/ns)
    smdinicv=7.3, smdendcv=8.3	        ! start and end point on the collective variable
    smdk=10.0				! force constant of the restraint potential (kcal/mol·cv_unit2)
    smdnpath=5				! number of paths
    smdpathfrag=10			! fragments on the path
    reversefrag=5			! fragments to reverse the movement direction
/
```
FSATOOL saves the snapshots of each path every savetrajstep steps to a unique NETCDF file in the "procinfo" directory. For example, "traj_0.nc" only has the snapshots on the first path. 0 is just the index of the path. When the path index is larger than smdnpath, the simulation will be terminated.

The movement direction on the path can be changed by the reversefrag parameter. For example, if smdpathfrag=10 and reversefrag=5, it means there are 10 fragments on the path. At the beginning, the molecule moves forward from the start point. If 5 fragments are completed, it reverses the direction and moves back to the start point. When this is done, it starts to move forward again from the middle point. And the direction is reversed again if it hits the end point. In summary, FSATOOL completes two short SMD calculations at a time, one is in the forward direction and the other is in the backward direction.

The average free energy profile of all the paths is saved into a file named "smd_pathfree.txt" in the "procinfo" directory.
```
!   length fraction
!             collective variable value
!                        forward work
!                                       forward free energy
!                                                 backward work
!                                                               backward free energy
!                                                                         averaged free energy
     0.000    15.100     0.000		0.549     0.000		1.159     0.483
     0.010    15.300    -0.150		0.399     0.077		1.236     0.447
     0.020    15.500    -0.136		0.413    -0.014		1.145     0.408
     0.030    15.700    -0.390		0.159    -0.030		1.129     0.273
```