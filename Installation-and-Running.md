# Dependencies

The program uses intel math kernel library (MKL), i.e., levels 1-3 of MKL_BLAS and MKL_LAPACK to perform the large scale linear algebra.

MKL can be accessed free of charge for individual use. Please consult the [intel free software tools](https://software.intel.com/en-us/qualify-for-free-software) for more information. 
Due to extensive application of MKL, the package works best if `mpif90` is used with intel fortran compiler. However, gnu compiler can be used as well.

To install the package, the user has to make sure that MKL is installed properly. The root directory of MKL should be automatically saved in the macro `MKLROOT` which can be checked by typing `echo $MKLROOT`. Otherwise, it will be specified explicitly as explained in the step by step installation below.

It is important to compile BDpack with the same compilers which are used for making MKL libraries `mkl_blas95_lp64.a` and `mkl_lapack95_lp64.a`. This can be done very easily by recompiling the modules `mkl95_blas` and `mkl95_lapack` which are located in `interfaces/blas95` and `interfaces/lapack95` of MKL root directory, respectively.

# Step by step installation

BDpack has been tested on several machines using OpenMPI MPI fortran compiler, `mpif90`. For complete installation of the package, the following steps should be performed:

1- Download the zip or tar file to the destination directory on your Linux machine.

2- Unzip or untar the package to a directory named BDpack, for instance:

```
mkdir ./BDpack | tar xf <tar file> -C ./BDpack --strip-components=1
```

3- Make sure that `mpif90` is installed on your machine:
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
4- In any directory, type `$echo $MKLROOT`. If no address is returned for root directory of MKL, `MKLROOT` should be explicitly specified in the file `make.inc` which locates in `src` directory of the package. In other words, modify the `MKLROOT` line in `make.inc` file by uncommenting it and typing the address of MKL: i.e., `MKLROOT = <Address of MKL>`.

5- To compile the codes which are located in the `src` directory, simply type in the `src` directory:
```bash
$ make
```
6- The auxiliary codes (which are used in the [[Tutorials|https://github.com/amir-saadat/BDpack/wiki/Tutorials]]) are located in the `src/utils` directory. In the `src` directory, type:
```bash
$ make utils
```
# Running BDpack projects

1- Upon proper installation of the program, the executable file `BDpack` is built in `BDpack/bin/` directory.

2- The program can get started in any directory which contains `BDpack` and `input.dat` files and `data` directory by using the standard run command of the OpenMPI:
```bash
$ mpirun -np x BDpack/bin/BDpack
```
with x replaced by the number of processes.

3- For practice on how to use BDpack, several examples are provided in `BDpack/projects/`. A sample form of `input.dat` can be found in given examples. The parameters are specified with their names followed by a separator `:` and their values:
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