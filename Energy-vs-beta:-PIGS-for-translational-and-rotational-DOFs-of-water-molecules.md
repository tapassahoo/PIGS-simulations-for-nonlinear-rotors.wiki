Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **TIP4P/2005** model potential. In our code we use calling_tip4p_2005.f subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

***

## 1. List of simulations for 2-_p_-H2O

### 1. 1. Energy vs beta at fixed tau = 0.001 K-1

**Initial configuration**

* ` Lattice spacing is 3.0 Angstrom `
 
`P = [4, 6, 8, 10, 14, 20, 30, 40, 60, 70, 80, 90, 100] `

`MC Blocks=10,000`

`MC Pass=200`

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

`/work/tapas/nonlinear-rotors/PIGS-TransAndRotDOFs-Rpt3.0Angstrom-tau0.001Kinv-Blocks10000-Passes200-System2-p-H2O-e0vsbeads* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [0.15,0.15,0.15,0.15,0.15,0.15,0.15,0.15,0.15,0.15]
* self.step       = [0.15,0.15,0.15,0.12,0.12,0.12,0.12,0.12,0.12,0.12]
* self.level      = [   1,   2,   2,   2,   2,   3,   3,   3,   3,   3]

Analysis incomplete: Skipped data from the beginning - 0, 20000, 30000, 35000. 

***
