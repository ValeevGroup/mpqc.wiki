# Understanding LAPACK options

The `--integer8` option indicates that BLAS/LAPACK assume integer arguments are 64-bit.  This is not the default for Fortran compilers but it is quite common.

Below are some examples of 32-bit and 64-bit BLAS/LAPACK libraries and how to tell which one you're using.

## ACML
```
<32-bit> acml/5.3.1/gfortran64
<64-bit> acml/5.3.1/gfortran64_int64
```

## ESSL

The 64-bit build of ESSL is not available on Blue Gene/P or Blue Gene/Q (yes) but is available on POWER systems.

```
<32-bit> libessl*.* 
<64-bit> libessl*6464*.*
```

## GotoBLAS and OpenBLAS

## MKL


# Example Builds
## MPI and GotoBLAS

In this case, GotoBLAS2 1.13 was compiled with gfortran and the 64-bit integer interface.  The desired MPI compiler scripts are used.
```
../configure \
--lapack="-L/soft/libraries/unsupported/GotoBLAS2-1.13/gfortran/ -lgoto2_barcelonap-r1.13 -lgfortran -lpthread" --integer8 \
--mpicc=mpicc CC=mpicc CXX=mpicxx F77=mpif77
```