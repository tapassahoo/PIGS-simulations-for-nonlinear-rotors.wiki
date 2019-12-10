Rotational constants used for a water molecule are given below 

``A = 5.1820 cm-1``
``B = 0.851794 cm-1``

We have performed the simulations on **pesch3fph2-180.pot** model potential. 

**Expectation values are estimated at the last MC Pass in MC simulations.**

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

***

1. ### Simulations for N=1 at fixed tau = 0.001 K-1
**A set of nearest neighbouring distances -**

`r = 3.7 Angstrom `
 
`P = [4, 6, 8, 10, 12, 14, 16, 18, 20, 30, 40, 50, 60, 70, 80, 90, 100] `

`MC Blocks=100,000`

`MC Pass=100`

***

`/work/tapas/symmetric-top/PIGS-RotDOFs-Rpt3.7Angstrom-tau0.001Kinv-Blocks100000-Passes100-System1-o-CH3F-e0vsbeads* `


**self.step in inputFile.py is a list of MC step size for angular DOFs.**

self.step = [0.05 for i in range(100)]

_Final results are produced by skipping 0 and 50000 data points from the beginning. Final results have been published by excluding 50000 data points from the begining._