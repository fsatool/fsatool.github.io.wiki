SurfPB is a electrostatic potential calculation and visualization tool for biomolecules. It solves the Poisson-Boltzmann equation and plots the electrostatic potential data on the molecular surface.


# General workflow

  * Find the atoms on the molecule surface.
  * Triangulate the SES and SAS surface and calcualate the area.
  * Space discretization by evenly distributed grids.
  * Label the grids in different regions (within VDW surface, SES surface and SAS surface).
  * Determine the dielectric constants between neighbour grids
  * Solve the Poisson-Boltzmann equation
  * Calculate the binding energy
  * Optimize the structure and calculate the entropy contribution (only valid with a topology file)
  * Calculate the binding free energy (only valid with a topology file)

# Usage
To perform the calculationi by SurfPB, users can run the following command
```
mpirun -n nproc fsatool surfpb -i inputfile
```
Here the last argument "inputfile" is optional (default surfpb.in), it contains a namelist "surfpb" with all the required parameters.

# Parameters

```
&surfpb
    pqrfile    = "./mol/pep.pqr"     ! coordinate file 1, PQR file
                                     ! only for solvation free energy calculation, not complex
    crdfile    = "./mol/pep.crd"     ! coordinate file 2, AMBER CRD file
    trajfiles  = "./mol/pep.nc"      ！coordinate file 3, AMBER trajectory file, NETCDF format
                                     ! pqrfile, crdfile and trajfiles, only one of them can 
                                     ! be presented in the namelist.

    iftripletrajs=.true.             ! the calculation can be performed for snapshots 
                                     ! in a single trajectory file (iftripletrajs=.false.)
                                     ! or three trajectory files (iftripletrajs=.true.).
                                     ! for the latter, receptor and liagand are simulated independently.
    skipinitdata = 1                 ! skip initial snapshots in the coordinate file (default 0)              
    skipdata = 1                     ! skip successive snapshots in the coordinate file (default 0)
    topfile    = "./mol/pep.top"     ! AMBER topolgy file, it must be presented with crdfile or trajfiles

    isolmodel = 1                    ! continuum model in the solvation free energy calculation
                                     ! isolmodel=1: "PBSA", Poisson-Boltzmann Surface Area method (default)
                                     ! isolmodel=2: "GBSA", GBNeck2 Generalized Born Surface Area method
                                     ! GBNeck2 reference paper: J. Chem. Theory Comput. 2013, 9, 2020−2034

    molarray = 1,0,2                 ! molecules in a receptor (on the left side of 0) or
                                     ! in a ligand (on the right side of 0)
                                     ! if there is no 0 in molarray, like molarray = 1, 2, then
                                     ! the system is assumed as a monomer. SurfPB just doest
                                     ! solvation free energy calculation.
    saltcon = 0.100                  ! ion concentration in solution (unit M/L) (default 0.0)
    epsin = 1.0                      ! dielectric constants in the solute
    epsout = 80.0                    ! dielectric constants in the solvent
    temperature = 298.15             ! temperature (unit K)(default 298.15)

    ipbtype = 1                      ! Poisson-Boltzmann equation form in PBSA calculation
                                     ! ipbtype=1 (default), linear, ipbtype=2, nonlinear
 
    gridh = 0.5                      ! grid interval in the space (unit Angstrom)
    probe_r = 1.4                    ! radius of water molecule (unit Angstrom)
    inonpolar = 1                    ! specify the non-polar contribution to the solvation free energy (σ⋅SASA+b)
                                     ! nonpolar=1 (default): σ=0.00542, b=0.9200, nonpolar=2: σ=0.00500, b=0.0).
                                     ! nonpolar=3,4 are introduced in the Reference paper (J. Phys. Chem. B 2007, 111, 42: 12263-12274) 
                                     ! nonpolar=3: σ=0.1374, b=-3.1479, nonpolar=4: σ=0.0894, b=-0.8824
                                     ! note that in "PBSA" calculation, the surface area is calculated by the SAEES triangulation method
                                     ! (Comput Graph-Uk 2014, 38, 291-299)
                                     ! and in "GBSA" calculation, the surface area is calculated by the pwSASA method in the reference paper
                                     ! (J. Chem. Theory Comput. 2018, 14, 5797−5814)

    ientropy = 1                     ! calculate the entropy contribution in the binding free energy calculation (default 0)
    igb = 1                          ! apply the GBNeck2 model in the entropy calculation (default 0)
                                     ! 0: vacccum, 1: GBNeck2 generalized Born model
    imin = 1                         ! do the structure optimization before the normal mode analysis (default 1)
                                     ! 0: no optimization, 1: do optimization (default)

    icuda = 0                        ! specify the hardware for calculation 
                                     ! icuda = 0: perform calculation on CPU
                                     ! icuda = 1: perform calculation on GPU (default 0) 
/
```