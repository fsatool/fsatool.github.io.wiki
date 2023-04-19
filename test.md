
# Software Architecture 


![输入图片说明](https://images.gitee.com/uploads/images/2022/0211/152220_c0d108ef_9325662.jpeg "architecture .jpg")


# Installation

Users can install FSATOOL 2.0 by the following steps.

Step 1.	Install NVIDIA HPC SDK.
```
https://developer.nvidia.com/nvidia-hpc-sdk-downloads.
```
Step 2.	Compile NetCDF-Fortran and FFTW source codes by the nvfortran compiler.
```
NetCDF:		https://www.unidata.ucar.edu/software/netcdf/
FFTW:		http://fftw.org/
```
Step 3.	Set the environment variables NETCDFDIR and FFTWDIR with their directories.
Step 4.	Change to the FSATOOL directory and compile the source codes with the command "make".
Step 5.	Copy the generated executable file "fsatool" to any place you want to do the simulation or analysis work.

# Usage
```
Execute the command 

   mpirun -n nproc fsatool modname taskname -i inputfile

   "nproc" is the number of processes in the calculation.
   "modname" specifies the module to run.
   "taskname"(optional) gives the task name in each module.
   "inputfile"(optional) is a user-defined input parameter file. 

All the available modname, taskname and default inputfiles are listed as follows:

   modname=sim,                           inputfile=sim.in
   modname=msm,                           inputfile=msm.in
                     taskname=cluster     inputfile=cluster.in
                     taskname=lumping     inputfile=lumping.in
                     taskname=tpt         inputfile=tpt.in
                     taskname=check       inputfile=check.in
                     taskname=tram        inputfile=tram.in
                     taskname=picksnap    inputfile=picksnap.in
   modname=analysis, taskname=wham,       inputfile=wham.in
                     taskanme=gmm,        inputfile=gmm.in
                     taskanme=freehis,    inputfile=freehis.in
                     taskanme=contactmap, inputfile=contactmap.in
                     taskanme=phi,        inputfile=phi.in
                     taskanme=anm,        inputfile=anm.in
                     taskanme=cv,         inputfile=cv.in
                     taskanme=reducedim,  inputfile=reducedim.in
```
