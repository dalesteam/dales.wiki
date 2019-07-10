These are notes for installing Dales on different systems. (Work in progress, may not be completely accurate/sufficient/up to date. Please comment or fix if you find mistakes).


# Requirements
General requirements for installing Dales:
* NetCDF
* MPI
* a Fortran compiler, e.g. gfortran
* cmake
* make
* doxygen, dot, latex (optional)


# Specific instructions per operating system
## Fedora
```
sudo dnf install gcc-gfortran cmake netcdf-fortran-devel openmpi-devel
module load mpi/openmpi

cd dales
mkdir build
cd build
cmake ..
make
```
The command `module load mpi/openmpi` is needed also before launching Dales - it has to be
run once in every new terminal (unless added to the shell initialization files).

## MacOS
Use [brew](https://brew.sh/) to install the dependencies.

## Raspberry Pi 3B / Raspbian

Install dependencies with the following command, then compile as usual.
```
sudo aptitude install libnetcdf-dev mpich gfortran make cmake
```

Note: -march=native does not work on ARM with gfortran 4.9, which comes with the old Debian Jessie. In the new release it is supposed to work.

Performance: 32 us / (grid point * time step) single core, 46 us / (grid point * time step) with 4 cores on a Raspberry Pi 3B. 60 s Bomex. Compiled with -O3, gfortran 4.9.

With -Ofast: 25 us / (grid point * step) 

## Raspberry Pi 4B / Raspbian 10 (Buster)

```
sudo apt install libnetcdf-dev libnetcdff-dev openmpi-bin gfortran make cmake
git clone https://github.com/dalesteam/dales.git
cd dales
mkdir build
export SYST=gnu-fast
cd build
cmake ..
make
```

Notes:

* with mpich instead of OpenMPI, DALES crashes in INIT_MPI.
* gcc and gfortran shipped is version 8.3.0. `-march=native` and thus `SYST=gnu-fast` now works.

# Specific machines / clusters

## Lisa
See the [users guide](https://userinfo.surfsara.nl/systems/lisa/user-guide/).
### Compilation
```
# -- load modules both for compilation and run script --
# eb is the EasyBuild system.
# the foss module is for gnu compilers and mpi
module load eb
module load foss/2017b
module load netcdf/gnu/4.2.1-gf4.7a

# -- compile --
export SYST=gnu-fast  
# enable aggressive optimization flags, to be added in Dales 4.2

cd dales
mkdir build
cd build
cmake ..
make
```

### Job script
```
#PBS -lnodes=2:ppn=16:cpu3
#PBS -lwalltime=2:00:00

module load eb
module load foss/2017b
module load netcdf/gnu/4.2.1-gf4.7a

# Path to the Dales program
DALES=~/dales/build2/src/dales.exe
EXPERIMENT=~/your_case_directory/

cd $EXPERIMENT
mpiexec $DALES namoptions.001
```

`cpu3` in the job script specifies a particular cpu type, see [job requirements](https://userinfo.surfsara.nl/systems/lisa/user-guide/creating-and-running-jobs#requirements). If omitted, the job may run on any available cpu type, which can confuse benchmarking by influencing the performance.

`ppn` is processes per node. The Lisa nodes have 8 cores, with hyperthreading 16 processes per node will fit.
Hyperthreading seems beneficial for Dales.

`mpiexec` by default launches as many MPI tasks as there are slots available. Note that the number of tasks should be compatible with `nprocx`, `nprocy` in the namelist (specify 0 to determine them automatically). Also, `itot` must be divisible by `nprocx`, and `jtot` by `nprocy`.