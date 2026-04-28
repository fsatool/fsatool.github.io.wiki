FSATOOL has a DeepFF module. It implements the [ViSNet](https://github.com/ElwynWang/ViSNet) model for molecular dynamics simulation. The parameters in the model must be trained on PyTorch beforcehand.

# Load a trained ViSNet model
  FSATOOL can load a trained ViSNet model by the command
```
mpiexec -np 1 fsatool analysis deep -i input.in
```
  The input parameter file input.in has the following parameters
```
&deep
  task = "gnnpredict"       ! do prediction by graph neural network 
  icudagroup = 1            ! do prediction on GPU
/

&gnn
  networkfile = "network.txt"     ! graph neural network model
  molnames = "molecule"           ! moleclecule name

  batchsize = 1                   ! batchsize in prediction
  lossfunction = "mae"            ! loss function
  ifbuildedgeatruntime = .false.  ! if false, build all edges when the whole dataset are loaded
/
```
Here, molnames="molecule" means there are two related files corresponding to the sample molecule. The first is its standard PDB file "molecule.pdb". The second is its coordinate file "molecule.deeptraj" (with atom forces and total energies as labels)
When the prediction is done. It generates two files. "energy_prediction_result.txt" contains the predicted energies and "force_prediction_result.txt" contains the predicted forces.

# Molecular dynamics simulation
The molecular dynamics simulation with DeepFF runs as in the case with emperical force field, see explanations [here](https://github.com/fsatool/fsatool.github.io/wiki/Molecular-dynamics-simulation).
```
mpiexec -np 1 fsatool sim -i input.in -pdb molecule.pdb -r restart_0.rst
```
  The input parameter file input.in has the following parameters
```
&sim
  deepmode=2,    ! specify the simulation with machine learning force field
  icuda=1, lagfreq=0.0, maxstep=60, printcvstep=10, savetrajstep=20, deltatime=0.001, kelvin0=300.0, iseed=0, ishake=0
/

&gnn
  networkfile = "network.txt"     ! graph neural network model
  molnames = "molecule"           ! molecule name
/
```

Shell scripts for prediction, minimization and simulation are presented [here](https://github.com/fsatool/fsatool.github.io/tree/master/ModFiles/DeepFF).

Trained ViSNet models with different layers and hidden channels are presented as follows.

[visnet_model_1l_256emb.tar.bz2](https://github.com/fsatool/fsatool.github.io/blob/master/ModFiles/DeepFF/network_1l_256emb_aspirin.zip) (1l means one layer, 256emb means 256 hidden channels)

[visnet_model_2l_256emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_2l_256emb.tar.bz2)

[visnet_model_3l_256emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_3l_256emb.tar.bz2)

[visnet_model_4l_256emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_4l_256emb.tar.bz2)

[visnet_model_5l_256emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_5l_256emb.tar.bz2)

[visnet_model_6l_256emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_6l_256emb.tar.bz2)

[visnet_model_7l_256emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_7l_256emb.tar.bz2)

[visnet_model_8l_256emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_8l_256emb.tar.bz2)

[visnet_model_9l_128emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_9l_128emb.tar.bz2)

[visnet_model_9l_16emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_9l_16emb.tar.bz2)

[visnet_model_9l_256emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_9l_256emb.tar.bz2)

[visnet_model_9l_32emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_9l_32emb.tar.bz2)

[visnet_model_9l_64emb.tar.bz2](http://biophy.hust.edu.cn/new/downloads/visnet_model_9l_64emb.tar.bz2)