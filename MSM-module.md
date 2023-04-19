# Markov state model module

This module in FSATOOL performs the Markov state model analysis work on the simulation data. The command is
```
mpirun -n nproc fsatool msm -i inputfile
```
here nproc is the number of processes in the calculation and inputfile is the input parameter file (default file name "msm.in") that contains two critical namelists (msm and trajs) with all the required parameters.
```
&msm
    ncluster=50				! number of clusters (microstates)
    lagstep=5				! step number to define the lag time
    nstate=5				! number of states (macrostates)
    clustermethod="kmeans"		! clustering method
					! it can be "kmeans, "kmedoids", "coordinate"
    lumpingmethod="pccaplus"	        ! lumping method, it can be "bace", "pcca", "pccaplus"
    startstate = 1			! initial state on the transition path
    endstate = 3			! end state on the transition path
    maxpath=3				! path number to extract from the flux network
/

&trajs
    cvfiles="levelinfo_0.txt"		! trajectory file of collective variables generated
					! by the sim module in FSATOOL
    coorfiles="leveltraj_0.nc"		! trajectory file of Cartesian coordinates 
					! optional, only required for the MSM analysis with structures
    skipinitdata=20			! skip the records at the beginning (default 0)
    cvindex=1, 2			! indices of the collective variables for MSM analysis
/
```
As to the parameter clustermethod, "kmeans"7, "kmedoids"8 are for the data clustering in the collective variable space and "coordinate" is for the structural clustering in the Cartesian coordinates space (kmedoids method8). And the parameter lumpingmethod, its available options, "bace", "pcca" and "pccaplus" are corresponding to BACE9, PCCA10 and PCCA+11,12 lumping methods, respectively.

To extract some structures from a trajectory file that belong to a particular microstate or macrostate, users can run the msm module with a picksnap namelist.
```
mpirun -n nproc fsatool msm picksnap
```
The parameters in the namelist are given below.
```
&picksnap
    coorfiles="level_0.nc"		! trajectory file of Cartesian coordinates
    cvcoorlen=10			! fraction of time lengths recording the structures and 
					! collective variables
					! it equals savetrajstep/printcvstep (see sim namelist)
    clusterindex=1,2			! extract all the structures in cluster 1, 2
    stateindex=1,2			! extract all the structures in state 1, 2
    stateclusterindex=1,2		! extract only the central structures of clusters
					! in state 1, 2
    msmdir="info/"			! directory that contains the MSM analysis results
/
```
The whole calculation follows a few successive steps. All the output data files are saved in the "info" directory.
At the clustering step, FSATOOL generates two files: "clusterindex.txt" and "clusters.txt".

(1) "clusterindex.txt" saves the statistics data of each cluster (microstate)
```
! snapshot number, trajtype, cluster number, skip initial cv data, cv number, level number
       380     0    40    20     3     1
! time step size in molecular dynamics simulation
     0.020
! cluster index, scope, snapshot number, center snapshot, collective variables of the center snapshot
      1       9       9      332    9.417    6.543    15.723
      2      14       5        6    6.282    7.033    24.659
      3      27      13       30    7.010    6.587    19.189
```

(2) "clusters.txt" saves the information of all snapshots thar are grouped by the cluster index.
```
! snapshot index, cluster index, trajectory index, collective variables
      281      1      6    9.248    6.556    10.507
      286      1      6    9.439    6.577    10.751
      290      1      6    9.423    6.455    11.153
      327      1      6    9.637    6.534    14.508
```
At the Markov state model analysis step, it generates two files: "tcm_reduce.txt" and "tpm.txt".

(3) "tcm_reduce.txt" saves the transition counts between clusters (microstates)
```
    4.    0.    0.    0.    0.    0.    0.    0.    0.    0.
    0.    0.    0.    0.    0.    0.    0.    0.    0.    0.
    0.    0.    0.    0.    1.    0.    0.    1.    1.    0.
```
(4) "tpm.txt" saves the transition probabilities between the clusters
```
0.2352940004E+00	0.0000000000E+00	0.0000000000E+00	0.0000000000E+00	0.0000000000E+00
0.0000000000E+00	0.0000000000E+00	0.0000000000E+00	0.0000000000E+00	0.0000000000E+00
0.0000000000E+00	0.0000000000E+00	0.2804341452E-01	0.0000000000E+00	0.0000000000E+00
0.0000000000E+00	0.0000000000E+00	0.0000000000E+00	0.0000000000E+00	0.0000000000E+00
```
At the lumping step, it generates two files: "stateindex.txt" and "states.txt".

(5) "stateindex.txt" saves the statistics data of each state (macrostate)
```
!	total state number, reduced cluster number and reduced snapshot number
     5        49       504 
!	state index, scope, cluster number, snapshot number, center cluster, center snapshot, collectives of the center snapshot
      1       6       6       23      23      106    7.286    1.113     9.603    14.286
      2      13       7       46      45      123    6.204    0.510    12.631    21.385
      3      27      14      197      47      169    9.484    0.035    17.541    16.979
      4      32       5       41      39      449    2.645    0.261    11.128     1.827
```
(6) "states.txt" saves the information of all clusters that are grouped by the state index.
```
! state index, reduced cluster index, original cluster index, center snapshot, center snapshot cv
      1       3       3      109    7.819    1.024    11.808    10.948
      1       9       9      129    7.004    0.574    11.963    22.700
      1      22      22      124    5.553    1.096    10.630    19.369
```
At the tpt analysis step, it generates two files: "statenetflux.txt" and "stateinfo.txt".

(7) "statenetflux.txt" saves the transferring net fluxes between states (macrostates)
```
0.000000000	0.004970543	0.000000000	0.000000000	0.004082407
0.000000000	0.000000000	0.006375739	0.002677211	0.000000000
0.000000000	0.000000000	0.000000000	0.000000000	0.000000000
0.000000000	0.000000000	0.002677211	0.000000000	0.000000000
```
(8) "stateinfo.txt" saves the information of each state in the folding network
```
! state index, Pfold value, Punfold value, stationary distribution probability
    1    0.00000000    1.00000000    0.00029420
    2    0.99407026    0.00592974    0.03204585
    3    1.00000000    0.00000000    0.14713515
```
