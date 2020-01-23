Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **TIP4P/2005** model potential. In our code we use calling_tip4p_2005.f subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

Data stored in **graham.computecanada.ca**

Current status: **Submitteded**

***

1. ### Simulations for N=2 at fixed tau = 0.001 K-1
**A set of nearest neighbouring distances -**

`r = [2.5, 3.0, 3.5, 4.0, 4.5, 5.0, 5.5, 6.0, 6.5, 7.0, 7.5, 8.0, 8.5, 9.0, 9.5, 10.0] Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200]`

`MC Blocks=10,000`

`MC Pass=100`

***

`/scratch/tapas/nonlinear-rotors/PIGS-TIP4P-2005-RotDOFs-RptrVALUEAngstrom-tau0.001Kinv-Blocks10000-Passes100-System11-p-H2O-e0vsbeads* `


**self.step in inputFile.py is a list of MC step size for angular DOFs.**

self.step = [0.1 for i in range(100)]

_Final results are produced by skipping 0 and 5000 data points from the beginning. Final results have been published by excluding 5000 data points from the begining._