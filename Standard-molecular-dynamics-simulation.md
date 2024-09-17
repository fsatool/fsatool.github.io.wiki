Now, we begin to use FSATOOL to do the standard molecular dynamics simulation for trpcage.

First, we must prepare an input parameter file "sim.in"
```
    &sim
        ipb=1, discut=10.0, icuda=1
        lagfreq=5.0             ! collision frequency in Langevin dynamics (ps-1)
        printcvstep=1000        ! time steps to write out the time, replica index, trajectory index,
                                ! potential energy and collective variables
        savetrajstep=10000      ! time steps to save the Cartesian coordinates of atoms
        deltatime=0.001         ! time step size to update the coordinates and velocities of atoms (ps)
        kelvin0=300.0           ! simulation temperature (Kelvin)
        iseed=0                 ! specify a random seed for the generation of the velocities of atoms
                                ! iseed=0 : directly copy the velocities from the restart file
                                ! iseed>0 : set the random seed by the iseed value
                                ! iseed<0 : set the random seed by the system clock time
    /
```

Besides the parameters for molecular dynamics simulation, sometimes we want to monitor the changes of collective variables in the simulation. The definitions are given in the "fsacolvar" namelist in the same "sim.in" file. In this simulation, we use two collective variables for trpcage. One is C-α RMSD to the native structure and the other is the number of hydrogen bonds in the backbone.

```
    &fsacolvar
      cv_type = 'RMSD'
      cv_i =     5,    19,    38,    59,    78,    95,   119,   138,   160,   172,   179,   194,   200,   211,   222,   229,   261,   275,   289,   295, 0, 
      cv_r = 
        14.758,     22.404,     15.961,     18.443,     23.271,     15.127, 
        19.676,     22.007,     18.560,     17.509,     18.820,     18.192, 
        19.244,     18.102,     14.836,     22.650,     18.638,     16.586, 
        21.725,     16.337,     19.542,     20.342,     13.478,     17.310, 
        23.832,     13.253,     15.674,     25.426,     12.651,     19.172, 
        25.992,     16.302,     20.302,     29.699,     16.736,     21.385, 
        30.415,     13.090,     20.283,     29.755,     13.954,     16.564, 
        32.817,     16.153,     15.709,     30.655,     19.353,     15.525, 
        30.148,     22.357,     17.924,     26.653,     23.300,     19.265, 
        24.551,     25.812,     17.226,     24.218,     29.296,     18.864, 
    /

    &fsacolvar
      cv_type = 'N_OF_BONDS'
      cv_i =   35,   94,   56,  118,   75,  137,  116,  178,  135,  178, 
      cv_r =  3.0
    /
```

The formal simulation is performed by the command.

```
    mpirun -np 1 fsatool sim -i sim.in -p 1l2y.top -r restart_0.rst
```

During the simulation, FSATOOL records the time, potential energy and collective variables in the file "levelinfo_0.txt" in the "procinfo" directory.  The data are as follows.

```
     0.001  0     1  -12691.104   0.769   3.448
     0.002  0     1  -12757.114   0.574   3.660
     0.003  0     1  -12875.245   0.607   3.879
     0.004  0     1  -12821.872   0.666   3.848
     0.005  0     1  -12920.117   0.651   3.902
     0.006  0     1  -12946.121   0.771   3.537
     0.007  0     1  -12873.180   0.821   3.499
     0.008  0     1  -13113.152   0.757   3.533
     0.009  0     1  -13043.214   0.784   3.608
     0.010  0     1  -13066.185   0.658   3.671
```

The coordinates are saved in the file "leveltraj_0.nc" in the same directory.

# Simulation example by FSATOOL
Here is a [example](https://github.com/fsatool/fsatool.github.io/blob/master/images/manual/remd_simulation_files.tar.bz2) that shows how to do the simulation by FSATOOL. To run the example, we do the following steps.
1. Download and unzip the packed file and change path to the directory
```
     git clone https://github.com/fsatool/fsatool.github.io
     cp fsatool.github.io/images/manual/remd_simulation_files.tar.bz2 .
     tar -xjvf remd_simulation_files.tar.bz2
     cd ./remd_simulation_files
```
2. Copy the executable file **fsatool** to the current directory
```
     cp {FSATOOL_HOME}/fsatool .
```
3. Run the structure optimization
```
     ./step1_optimize.x
```
It generates a folder named "procinfo". The optimized structure (*.rst) is placed in the folder.

4. Run the replica exchange molecular dynamics (REMD) simulation
```
     ./step2_simulation_remd.x
```
It generates many simulation files in the 'procinfo" folder, like the collective variable file (levelinfo_0.txt), coordinate file (leveltraj_0.nc) and restart file (restart_0.rst).

5. Calculate the free energy surface by weighted histogram analysis method (WHAM)
```
     ./step3_calculate_free_energy.x
```
It generates three folders. "epot" contains the distribution in the potential energy space at every temperature level, "repkelvinprob" contains the distribution in the temperature space for every replica, "freeenergy" contains the free energy data at every temperature level.

6. We can plot the free energy surface by the MATLAB script in the current directory.
```
     ./step4_plot_free_energy_matlab.m
```