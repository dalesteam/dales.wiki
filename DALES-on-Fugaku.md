# DALES setup on Fugaku

7.6.2021, by Fredrik Jansson

Branch to4.4_fredrik contains a few fixes needed on Fugaku, in particular the compiler settings for cmake.

## Spack setup (one-time)

On Fugaku the spack package system is used to manage modules and libraries. We need it for fftw, netcdf and perhaps HYPRE. Currently the system-wide spack installation points to an older language  environment `tcsds-1.2.29`, which doesn't work well with DALES due to MPI problems.
(/vol0004/apps/oss/spack/etc/spack/packages.yaml refers to lang/tcsds-1.2.29).

As a work-around, we can set up a private spack environment. See [Fugaku manual](https://www.fugaku.r-ccs.riken.jp/doc_root/en/user_guides/FugakuSpackGuide-0316-2021/html/intro.html#using-private-instance).
Follow the steps, with these modifications: 
* In step 3.2, replace `tcsds-1.2.29` by `tcsds-1.2.31` in `$(HOME)/.spack/linux/compilers.yaml`
* In step 3.3, don't link to the public instance 
* In step 3.4, replace `tcsds-1.2.29` by `tcsds-1.2.31` in `$(HOME)/.spack/linux/packages.yaml`


Submit an interactive job and install the spack modules
```
pjsub --interact -L "node=1" -L "rscgrp=int" -L "elapse=4:00:00" --sparam wait-time=900 --mpi max-proc-per-node=48
spack install fftw openmp=True
spack install netcdf-fortran
```

## Compiling DALES

There are two Fujitsu compilers, named `mpifrtpx` (cross compiler usable on login node) and
`mpifrt` (usable on compute nodes). Currently the DALES CMakeList specifies the cross compiler, so these steps work on the login node.

```
. ~/spack/share/spack/setup-env.sh
spack load netcdf-fortran%fj
spack load fftw%fj

# workaround for library errors in git after loading spack                                   
export LD_LIBRARY_PATH=/lib64:$LD_LIBRARY_PATH

export SYST=FX-Fujitsu
export LDFLAGS="-lhdf5_hl -lhdf5"

mkdir build
cd build
cmake ../dales -DUSE_FFTW=True
make -j 4 2>&1 | tee compilation-log.txt
```


