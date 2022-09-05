# Instaling DALES on DelftBlue

## General system information

https://doc.dhpc.tudelft.nl/delftblue/ (requires login)

## Compiling DALES
(5.9.2022, works without FFTW library)

```
module unload gcc/10.2.0
module load 2022r2
module load openmpi/4.1.1
module load netcdf-fortran/4.5.3
module load cmake/3.21.4
# for FFTW, not yet used:
module load intel-mkl

git clone https://github.com/dalesteam/dales
cd dales
mkdir build
cd build

export SYST=gnu-fast
cmake .. 
make -j 8
```


### Wishes & problems

HYPRE is not yet available in the 2022r2 module set (except for the intel compiler)

When using FFTW library:

* gfortran 8.5.0 reports an error on contiguous, issue: https://github.com/dalesteam/dales/issues/78
* `module load fftw3/openmpi/gcc/64/3.3.8` is incompatible with rest of environment. Should use intel-mkl instead, which requires modifying compiler and linker flags. https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl-link-line-advisor.html 
