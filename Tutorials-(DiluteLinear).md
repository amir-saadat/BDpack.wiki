This tutorial, provides practical examples in Brownian dynamics simulation of polymeric solutions. It is aimed to  clearly show the steps of the simulations using the package. Moreover, it will be shown that BDpack results are in excellent agreement with analytical formulations as well as BD simulations of flexible and semi-flexible chains available in the literature.

### Example 1: Equilibrium distribution of segmental length and end-to-end distance:

In this example, an ensemble of 1000 bead-spring chains with 20 springs under equilibrium condition is simulated. The chains are in *theta*-solvent (EV is not present) and are under free-draining condition (HI is not present). The entropic force between the beads is considered to follow *Hookean* force-law. The input file for this example is provided in `BDpack/projects/example_1/`. In this directory, type:

```
  $mpirun -np <No. processes> ../../bin/BDpack
```

Note that, the number of chains divided by the number of processes should be an even number. Upon successful running of the program, the output files will be generated in the directory `data`. Moreover, for a 20 spring chain with Hookean springs and under theta-solvent and free-draining condition, the theoretical values of end-to-end distance and radius of gyration are known:

File name | Content | Theoretical value
--------- | ------- | -----------------
  QeeSq   | Time averaged value of "ensemble averaged squared end-to-end distance" | 60
  QsprSq  | Time averaged value of "ensemble averaged squared spring connectivity vector" | 3
  RgSq    | Time averaged value of "ensemble averaged squared radius of gyration" | 10.48

The probability distribution functions of end-to-end distance and segmental length are commonly used to interpret the simulation results. In order to evaluate pdf, BDpack provides an auxiliary tool (the user compile the utilities before this step as instructed in [Installation and Running](https://github.com/amir-saadat/BDpack/wiki/Installation-and-Running) part). The information regarding springs connectivity vector is stored in `data/q.equil.dat`. In the directory `data` type:

```
  $../../../bin/pdf --file q.equil.dat --nCh 200000 --nSeg 20 --nbinSeg 30 --nbinCh 30
```

The PDF results will be stored in `PQee.dat` and `PQspr.dat` for end-to-end distance and spring length, respectively.

<img src="https://github.com/amir-saadat/BDpack/blob/master/projects/example_1/data/pdf.png" width="500">

As expected a Gaussian distribution is obtained. Moreover, the PDF for segmental length is equivalent to the results of Fig. 1 reported by [Herrchen and &Ouml;ttinger (1997)](doi:10.1016/S0377-0257(96)01498-X).

### Example 2: Simulations of Hookean dumbells in the presence of HI:

In this example, various material functions for an ensemble of 50000 Hookean dumbells with hydrodynamic interaction in theta-solvent under steady shear flow are predicted. The pre-averaged Oseen-Burgers (Zimm) tensor and Rotne-Prager-Yamakawa (RPY) tensor with *h**=0.15 are assumed. The input file for this example is provided in `BDpack/projects/example_2/`. 

First, an initial configuration is generated for an ensemble of 50000 Hookean springs. In the directory `data` type:

```
  $../../../bin/cnfgen --file q.st.dat --nCh 50000 --nSeg 1
```

Next, type:

```
  $mpirun -np <No. processes> ../../bin/BDpack
```

The table below summarizes the file names and contents which is obtained in this example:

File name | Content
--------- | -------
 EtavsWi  | polymer contribution to viscosity as a function of *Wi*
 Psi1vsWi | first normal stress coefficient as a function of *Wi*
 Psi2vsWi | second normal stress coefficient as a function of *Wi*

Note that all material functions are in nondimensional form [[Saadat and Khomami (2014)](http://dx.doi.org/10.1063/1.4873999)]. The exact same simulations were performed by [Zylka and &Ouml;ttinger (1989)](http://dx.doi.org/10.1063/1.456690). BDpack results are in excellent agreement with 
Figs. 1, 2, and 3 of their article.

<img src="https://github.com/amir-saadat/BDpack/blob/master/projects/example_2/data/dumbell.png" width="300">



### Example 3: Fractional extension of DNA in planar elongational flow:

In this example, the transient fractional extension and the steady state value of fractional extension at different flow strength is evaluated and compared with experimental and simulation results reported by [Schroeder *et al.* (2004)](http://pubs.acs.org/doi/abs/10.1021/ma049461l).

The table below summarizes the parameters which were chosen by [Schroeder *et al.* (2004)](http://pubs.acs.org/doi/abs/10.1021/ma049461l) to simulate 7-lambda DNA. Note that the nondimensional value of relaxation time was obtained based on characteristic time of a Hookean spring [Sunthar and Prakash (2005)](http://pubs.acs.org/doi/abs/10.1021/ma035941l).

Parameter | value
--------- | -------
 ![equation](https://latex.codecogs.com/gif.latex?%5Clambda_1%5E*)  | 90.9845
 *z** | 1.52415
 *d** | 0.5774

First, an initial configuration is generated for an ensemble of 300 chains with 28 springs. In the directory `data` type:

```
  $../../../bin/cnfgen --file q.st.dat --nCh 300 --nSeg 28
```

In the next step, the configuration of the chains is further equilibriated for about 8 relaxation times. In `BDpack/projects/example_3/ directory:

```
  $mpirun -np <No. processes> ../../bin/BDpack inp1.dat
```

The final configuration is used as the initial configuration for evaluating the transient and steady state fractional extension, In the `BDpack/projects/example_3/ directory:

```
  $cp ./data/q.rst.dat ./data/q.st.dat
```

Finally, the `inp2.dat` and `inp3.dat` are used to obtain the transient fractional extension:

```
  $mpirun -np <No. processes> ../../bin/BDpack inp2.dat
```

and steady state fractional extension:

```
  $mpirun -np <No. processes> ../../bin/BDpack inp3.dat
```

<img src="https://github.com/amir-saadat/BDpack/blob/master/projects/example_3/data/cs.png" width="500">