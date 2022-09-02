# Instaling DALES on DelftBlue

## General system information

https://doc.dhpc.tudelft.nl/delftblue/ (requires login)

## Compiling DALES
(Work in progress 2.9.2022, doesn't quite work yet)

```
module unload gcc/10.2.0
module load 2022r2
module load openmpi/4.1.1
module load netcdf-fortran/4.5.3
module load intel-mkl
module load cmake/3.21.4


#module load fftw3/openmpi/gcc/64/3.3.8


git clone https://github.com/dalesteam/dales
cd dales
mkdir build
cd build

export SYST=gnu-fast
cmake .. -DUSE_FFTW=True -DFFTW_LIB=$FFTWDIR/libfftw3.a -DFFTWF_LIB=$FFTWDIR/libfftw3f.a -DFFTW_INCLUDE_DIR=$FFTWINCLUDE
make -j 8
```


### Wishes & problems

HYPRE is not yet available in the 2022r2 module set (except for the intel compiler)

gfortran 8.5.0 reports an error
```
/home/fjansson/dales/src/modfftw.f90:165:34:

     p210_flat(1:itot*jmax*konx)=> fptr(1:itot*jmax*konx)
                                  1
Error: Assignment to contiguous pointer from non-contiguous target at (1)
/home/fjansson/dales/src/modfftw.f90:167:34:

     p201_flat(1:itot*konx*iony)=> fptr(1:itot*konx*iony)
                                  1
Error: Assignment to contiguous pointer from non-contiguous target at (1)
/home/fjansson/dales/src/modfftw.f90:178:6:

       p210_flat,  &       ! array; location of transform k is: in + k * idist
      1
```


### previous attempt 
this mixes compilers, fftw3 is not in the 2022r2 environment. Should use intel-mkl instead.

module load 2022r2
module load openmpi/4.1.1
module load netcdf-fortran/4.5.3
module load fftw3/openmpi/gcc/64/3.3.8
module load cmake/3.21.4

cmake .. -DUSE_FFTW=True -DFFTW_LIB=$FFTWDIR/libfftw3.a -DFFTWF_LIB=$FFTWDIR/libfftw3f.a -DFFTW_INCLUDE_DIR=$FFTWINCLUDE