
In what follows, the terminology `< >` is used to specify the parts that should be filled by user.

### Dependencies

* **Compiling MPI program**:

BDpack is parallelized using MPI and has been tested on several machines using Open MPI wrapper compiler `mpif90`. Therefore, the user needs to make sure that the Open MPI libraries are installed on the machine. You can check whether you have it installed by typing, for instance:

```
$ mpif90 --version
```
It is possible that you have Open MPI installed, but you need to `export` the address of the directory `bin` which contains the binary files of OpenMPI implementation. Equivalently, the explicit address can be used when an MPI binary file is invoked, i.e., `<Address to the bin directory of OpenMPI>/mpif90 --version`. The base level fortran compiler of `mpif90` can be intel compiler `ifort` or GNU compiler `gfortran` or any other compiler. You can switch between the two by using `$ export OMPI_FC=<The desired compiler>`. Please consult [Open MPI website](https://www.open-mpi.org/) to get the most updated information in this regard. In the rest of this documenation, it is assumed that `mpif90` is used as MPI wrapper compiler.

It is essential to compile BDpack with the same (or compatible) compiler which is used for making MPI libraries. Please consult [Open MPI website](https://www.open-mpi.org/) if you wish to recompile the MPI libraries.

If there are more than one version of intel compiler on you machine and you wish to use a specific one, consider using `$ source <Address to intel>/bin/ifortvars.sh intel64`. The same result can be achieved for GNU compilers using `update-alternatives` command.

It should be noted that BDpack was also tested with intel's MPI tools and `mpiifort` wrapper compiler.

* **Intel math kernel library (MKL)**:
 
The BDpack program uses MKL, i.e., levels 1-3 of MKL_BLAS and MKL_LAPACK to perform the large scale linear algebra.

MKL can be accessed free of charge for individual use. Please consult [Intel® oneAPI HPC Toolkit](https://software.intel.com/content/www/us/en/develop/tools/oneapi/hpc-toolkit.html) which contains both intel MPI compilers and MKL.
Due to extensive application of MKL, the package works best if `mpif90` is used with intel fortran compiler and intel processors. However, gnu compiler can be used as well.

To install the package, the user has to make sure that MKL is installed properly. The root directory of MKL may be automatically saved in the macro `MKLROOT` which can be checked by typing `$ echo $MKLROOT`. If it is not detected, the address to MKL directory will be specified explicitly as explained in the step by step installation below. If Intel oneAPI toolkit was successfully installed, use
```
. ~/intel/oneapi/setvars.sh`
```
to add all necessary environment variables including $MKLROOT and intel compilers.

It is essential to compile BDpack with the same (or compatible) compiler which is used for making MKL libraries `mkl_blas95_lp64.a` and `mkl_lapack95_lp64.a`. Otherwise, these two libraries should be recompiled using the appropriate source codes which are located in `interfaces/blas95` and `interfaces/lapack95` subdirectory of MKL root directory, respectively. Visit [intel website](https://software.intel.com/en-us/mkl-linux-developer-guide-fortran-95-interfaces-to-lapack-and-blas) for further information about this.

Moreover, due to dependency of fortran `.mod` files on compiler type and version, the files `blas95.mod`, `lapack95.mod`, `f95_precision.mod` may need to be regenerated and transferred to `<MKL root>/include/intel64/lp64/`. This can be done by compiling `blas.f90` and `lapack.f90` files which can be accessed in `<MKL root>/include`.

***

**Note1:** If you are working on a computing cluster as a user, it is likely that the intel package is already installed (for instance, you can double-check with `module avail intel`). In that case, you just need to make a new directory in your home directory and point to that when you are selecting a path during the recompilation of the dependency modules mentioned above. For instance, for recompilation using `pgi` Fortran compiler, navigate to the directory that contains the source code for the modules, i.e., `$MKLROOT/interfaces/blas95`, then run
```
$ make INSTALL_DIR=$HOMEDIR/mkl_pgi FC=pgf95
```
Do the same for lapack95 directory. Navigate to `$MKLROOT/interfaces/lapack95`. However, make sure to compile in a separate directory
```
$ make INSTALL_DIR=$HOMEDIR/mkl_pgi_lapack FC=pgf95
```
For some unclear reason, if you use the same directory, it doesn't copy the lapack95.mod to the include directory. Once both recompilations are complete, move the module files and library files generated in mkl_pgi_lapack to mkl_pgi and remove mkl_pgi_lapack:
```
$ cp $HOMEDIR/mkl_pgi_lapack/include/intel64/lp64/*.mod $HOMEDIR/mkl_pgi/include/intel64/lp64/
$ cp $HOMEDIR/mkl_pgi_lapack/lib/intel64/* $HOMEDIR/mkl_pgi/lib/intel64/
$ rm $HOMEDIR/mkl_pgi_lapack/ -rf
```
***


### Step by step installation

For complete installation of the package, the following steps should be performed:

1- Download the zip or tar file to the destination directory on your Linux machine.

2- Unzip or untar the package to a directory named BDpack. For instance, for tarball file:

```
$ mkdir ./BDpack | tar -xf <tar file> -C ./BDpack --strip-components=1
```

Alternatively, it is possible to clone the repository directly from github:

```
$ git clone https://github.com/amir-saadat/BDpack
```

3- Make sure that MPI is installed on your machine:
```
$ mpif90 --version
```
If you wish to use intel compiler, use:
```
$ export OMPI_FC=ifort
```
or
```
$ export I_MPI_F90=ifort
```
and for gnu compiler, use:
```
$ export OMPI_FC=gfortran
```
4- In any directory, type `$echo $MKLROOT`. If no address is returned for root directory of MKL, `MKLROOT` should be explicitly specified in the file `make.inc` which is located in `src` directory of the package. In other words, modify the `MKLROOT` line in `make.inc` file by uncommenting it and typing the address of MKL: i.e., `MKLROOT = <Address of MKL>`.

5- To compile the codes which are located in the `src` directory, simply type in the `src` directory:
```bash
$ make
```
6- The auxiliary codes (which are used in the [[Tutorials|https://github.com/amir-saadat/BDpack/wiki/Tutorials]]) are located in the `src/utils` directory. In the `src` directory, type:
```bash
$ make utils
```
### Running BDpack projects

1- Upon proper installation of the program, the executable file `BDpack` is built in `<BDpack root>/bin/` directory.

2- The program can get started in any directory which contains `BDpack` and `input.dat` files and `data` directory by using the standard run command of the OpenMPI:
```bash
$ mpirun -np x <BDpack root>/bin/BDpack input.dat
```
with x replaced by the number of processes.

3- For practice on how to use BDpack, several examples are provided in `<BDpack root>/projects/`. A sample form of `input.dat` can be found in given examples. The parameters are specified with their names followed by a separator `:` and their values:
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