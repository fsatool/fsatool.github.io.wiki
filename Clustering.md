# Clustering Command

The MSM module in FSATOOL has a powerful clustering function. It can do the structure clustering for thousands to millions of molecular structures on a multi-GPU platform. The usage is
```
       mpirun -np nproc fsatool msm cluster -i cluster.in
```
Here "nproc" is the number of processes used in the calculation. "fsatool", "msm" and "cluster" are just the keywords in the command. All the required parameters must be presented in a file "cluster.in".

# Clustering parameters
  The required parameters for clustering are listed in the following namelist.
```
&cluster
  ifgpubench=.false.,            ! This is for the comparison between CPU and GPU.
                                 ! If ifgpubench=.true. the clustering calculations on CPU and GPU use the same random numbers. And only a number of first "npicksnap" snapshots in each cluster are used for the determination of the cluster center. So, GPU and CPU can produce the same clustering results.
  ncluster=5                     ! Number of clusters in the calculation                            !
  npicksnap=32                   ! Selection of test centers in a cluster by K-means++ method
  clustermethod="coordinate"     ! Clustering the molecular structures by K-medoids method 
  datafile="leveltraj_0.nc"      ! Trajectory files that contain the snapshots of molecules
           "leveltraj_1.nc"
  skipinitdata=2                 ! Skip a number of snapshots at the beginning of every trajectory file
  trajtype=2                     ! Specify the trajectory file in the NetCDF format                         
  topfile="mol.top"              ! Specify the topology file of a molecule in the AMBER PARM7 format
  clusterselecttype="calpha"     ! Specify the selection of atoms in a molecule for clustering
                                 ! It can be allatom, backbone, calpha, sidechain, heavyatom, sideheavy
  randomseed=-1                  ! The seed for the generation of random numbers
  icuda = 1                      ! Do the calculations on GPU
  ifwriteclustersnaps=.true .    ! Write those snapshots in the same cluster to a common file.
                                 ! For example, "cluster_1.nc" contains all snapshots in the first cluster
                                 ! If it is .false., only a file named "cluster.out" are generated
  clusterscore="RSI"             ! Clustering score, it can be "RSI" or "DBI"
                                 ! RSI: Residue Similarity Index 
                                 ! DBI: Davies-Bouldin Index
/
```
# Clustering Results
Clustering results are saved in a file named "cluster.out". The data are explained as follows
```
! cluster index of a snapshot,  
                center snapshot of current cluster
            1            1                 ! info for snapshot 1
            2            2                 ! info for snapshot 2
            1            1                 ! ...
            4           31
            5            5
            5            5
            5            5
```
# Example data for Clustering
The followings are the topology file and trajectory files of a 33-residue fragment in protein Pin1 WW domain mutant. The whole dataset contains 1,400,000 snapshots. Please copy each URL link to the address bar of your browser and download.

[Fip35 topology file](http://biophy.hust.edu.cn/new/downloads/fip35_traj_leveltraj.top)

[trajectory_0 (200,000 snapshots)](http://biophy.hust.edu.cn/new/downloads/fip35_traj_leveltraj_0.nc)

[trajectory_1 (200,000 snapshots)](http://biophy.hust.edu.cn/new/downloads/fip35_traj_leveltraj_1.nc)

[trajectory_2 (200,000 snapshots)](http://biophy.hust.edu.cn/new/downloads/fip35_traj_leveltraj_2.nc)

[trajectory_3 (200,000 snapshots)](http://biophy.hust.edu.cn/new/downloads/fip35_traj_leveltraj_3.nc)

[trajectory_4 (200,000 snapshots)](http://biophy.hust.edu.cn/new/downloads/fip35_traj_leveltraj_4.nc)

[trajectory_5 (200,000 snapshots)](http://biophy.hust.edu.cn/new/downloads/fip35_traj_leveltraj_5.nc)

[trajectory_6 (200,000 snapshots)](http://biophy.hust.edu.cn/new/downloads/fip35_traj_leveltraj_6.nc)