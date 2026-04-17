FSATOOL has a DeeFF module. It implements the [ViSNet](https://github.com/ElwynWang/ViSNet) model for molecular dynamics simulation. The parameters in the model must be trained on PyTorch beforcehand.

# Load a trained ViSNet model
  FSATOOL can load a trained ViSNet model by the command
```
mpiexec -np 1 fsatool analysis deep -i input.in
```
  The input parameter file input.in has the following parameters
```
&deep
  task = "gnnpredict"       ! do graph neural network prediction
  icudagroup = 1            ! use gpu
/

&gnn
  networkfile = "network.txt"     ! ViSNet model file
  batchsize = 1                   ! batchsize in prediction
  lossfunction = "mae"            ! loss function
  molnames = "molecule"           ! moleclecule name
  ifbuildedgeatruntime = .false.  ! if false, build all edges when the whole dataset are loaded
/
```