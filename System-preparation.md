As an application of FSATOOL, we perform simulations and analyses for a mini-protein trpcage. All the required files are saved in the [Application directoy](https://gitee.com/chen_changjun/fsatool-2.0/tree/master/Application).

# Step 1. Download trpcage structure from Protein Data Bank

   Goto the [PDB official website](https://www.rcsb.org/) and download the file 1l2y.pdb. Remove all snapshots except the first one.

# Step 2. Prepare the topology file and coordinate file

   Run the following tleap shell in [AmberTool](https://ambermd.org/AmberTools.php).
```
    tleap -s -f tleap.x
    source leaprc.protein.ff14SB
    source leaprc.water.tip3p
    mol=loadpdb 1l2y.pdb
    solvatebox mol TIP3PBOX 8.0
    addions mol Cl- 0
    check mol
    saveamberparm mol 1l2y.top 1l2y.crd
    quit
```
It first puts the trpcage into a periodic box of waters and then generates a topology file "1l2y.top" and a coordinate file "1l2y.crd" from the AMBER ff14SB force file. The following figure shows the prepared system. It is produced by [VMD](https://www.ks.uiuc.edu/Research/vmd/).
![输入图片说明](https://foruda.gitee.com/images/1661926547694978900/d7a5df9d_9325662.jpeg "1l2y.jpg")

# Step 3. Structure optimization

   Generally, the initial structure is not a good start point for moleculoar dynamics simulation. It requires an optimization step. This can be done by FSATOOL. The input parameter file "opt.in" is as follows.
```
    &sim
        imin=1            ! specify the structure optimization task
        icuda=1           ! the task is performed on GPU
        ipb=1             ! SPME calculation on a periodic box system
        discut=10.0       ! cutoff distance in SPME calculation
        optmaxstep=2000   ! total optimization steps
        optsdpstep=1000   ! steepest descent optimization steps
        printcvstep=400   ! print energy and RMS
        drms=0.001        ! stop criterion for the optimization, root-mean-square of the force array
    /
```
Now, do the optimization by the command
```
    mpirun -np 1 fsatool sim -i opt.in -p 1l2y.top -c 1l2y.crd
```
The following outputs indicate that the optimization is completed successfully.
```
                    Structure Optimization
=============================================================
SDP and CG optimization steps     1000    1000
 
Step     1, Epot   -11148.631, RMS    0.097620
Step   400, Epot   -15146.063, RMS    0.004149
Step   800, Epot   -15746.616, RMS    0.002796
Step  1200, Epot   -16441.186, RMS    0.027246
Step  1600, Epot   -17068.498, RMS    0.004259
Step  2000, Epot   -17305.658, RMS    0.003489

Optimization has been finished!
```
After the optimization, FSATOOL generates a restart file "restart_0.rst" in the "procinfo" direction. This restart file contains the coordiantes and velocities of all atoms in the protein. It will be used in the formal simulation.