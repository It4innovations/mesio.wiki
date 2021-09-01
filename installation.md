
---

####  external dependencies

In the current version, the modules can be compiled and executed on Linux operating systems only. Some functionality requires third-party libraries that should be installed in the system before the installation process. Currently available wrappers are the followings:
Parallel graph partitioners:
 - [ParMETIS](http://glaros.dtc.umn.edu/gkhome/metis/parmetis/overview)
 - [PT-Scotch](https://www.labri.fr/perso/pelegrin/scotch/)
Sequential graph partitioners:
 - [METIS](http://glaros.dtc.umn.edu/gkhome/metis/metis/overview)
 - [Scotch](https://www.labri.fr/perso/pelegrin/scotch/)
 - [KaHIP](http://algo2.iti.kit.edu/kahip/)
 Other libraries:
 - [HDF5](https://www.hdfgroup.org/solutions/hdf5/)

#### building the library

For compilation Python-based framework [Waf](https://waf.io/book/) is used. The compilation process has two phases: **configuration** and **compilation**.  The former configures persistent data and checks available headers and libraries. The latter builds the library. It is mandatory to re-run the configuration process after any change of environment. The following commands build all modules if require libraries are available:
```sh
$ ./waf configure
$ ./waf
```
The compilation process builds all libraries and executables into the *build* directory. This directory should be added to ``LD_LIBRARY_PATH`` and ``PATH`` environment variables. Then it is possible to run mesio by the following command:
```sh
$ mpirun -n $N mesio -i INPUT_FORMAT -p INPUT_PATH -o OUTPUT_FORMAT -s STORE_PATH
```
where **N** is the number of MPI processes.

#### set up the environment

Before running the library, the following variables should be set according to the number of CPU cores per compute node (nCores) and the number of MPI processes processed per node (PPN):

 - OMP_NUM_THREADS - should be set to nCores/PPN
