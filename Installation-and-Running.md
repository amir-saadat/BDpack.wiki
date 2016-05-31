# Dependencies

The program uses intel math kernel library (MKL), i.e., levels 1-3 of MKL_BLAS and MKL_LAPACK to perform the large scale linear algebra. In particular, GBMV is used for banded matrix-vector products. SYMV and SYMM are used for cases in which one of the operands is a symmetric matrix, TRMV and TRMM are used when one of the operands is a triangular matrix, and GEMV, GEMM are called for the general matrix-vector and matrix-matrix multiplication, respectively. The QR factorization involved in the block Lanczos algorithm is done by GEQRF from the MKL_LAPACK followed by ORGQR. The Cholesky decomposition is performed with the POTRF routine. 

MKL can be accessed free of charge for individual use. Please consult the [intel free software tools](https://software.intel.com/en-us/qualify-for-free-software) for more information. 
Due to extensive application of MKL, the package works best if `mpif90` is used with intel fortran compiler. However, gnu compiler can be used as well.

To install the package, the user has to make sure that MKL is installed properly. The root directory of MKL should be automatically saved in the macro `MKLROOT` which can be checked by typing `echo $MKLROOT`. Otherwise, it will be specified explicitly.

It is important to compile BDpack with the same compilers which are used for making MKL libraries `mkl_blas95_lp64.a` and `mkl_lapack95_lp64.a`. This can be done very easily by recompiling the modules `mkl95_blas` and `mkl95_lapack` which are located in `interfaces/blas95` and `interfaces/lapack95` of MKL root directory, respectively.

# Step by step installation

BDpack has been tested on several machines using OpenMPI MPI fortran compiler, `mpif90`. For complete installation of the package, the following steps should be performed:

1- Make sure that `mpif90` is installed on your machine:
```
$ mpif90 --version
```
If you wish to use intel compiler, use:
```
$ export OMPI_FC=ifort
```
and for gnu compiler, use:
```
$ export OMPI_FC=gfortran
```
2- If `MKLROOT` is not recognized, it should be explicitly specified in `make.inc`.

3- The final step is to compile the codes which are located in the `src` directory. Simply type in the `src` directory:
```bash
$ make
```
4- The auxiliary codes (which are used in the [tutorials](https://github.com/amir-saadat/BDpack/wiki/Tutorials)) are located in the `src/utils` directory. In the `src` directory, type:
```bash
$ make utils
```
# Running BDpack projects

1- Upon proper installation of the program, the executable file `BDpack.exe` is built in `projects` directory.

2- The program can get started in any directory which contains `BDpack.exe` and `input.dat` files and `data` directory by using the standard run command of the OpenMPI:
```bash
$ mpirun -np x BDpack.exe
```
with x replaced by the number of processes.

3- A sample form of `input.dat` is provided in `projects` directory. The parameters are specified with their names followed by a separator `:` and their values:
```bash
driver        : dilute_bs
#---------------------------------------
# Configuration parameters
#---------------------------------------
nchain        : 2
nseg          : 10
tplgy         : Comb
Arms          : 2 2 4
nseg_ar       : 2
Rel-Model     : Rouse
...
```

4- All the output data will be provided in the directory `data`.