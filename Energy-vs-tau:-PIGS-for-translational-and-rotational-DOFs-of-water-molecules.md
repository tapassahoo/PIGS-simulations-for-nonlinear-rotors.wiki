Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **TIP4P/2005** model potential. In our code we use calling_tip4p_2005.f subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

***

## 1. List of simulations for 2-_p_-H2O

### 1. 1. Energy vs tau at fixed beta = 0.1 K-1

#### 1. 1. 1 **Initial configuration**

* ` Lattice spacing are 2.8 and 3.0 Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100] `

`MC Blocks=40,000`

`MC Pass=200`

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

`/work/tapas/nonlinear-rotors/PIGS-TransAndRotDOFs-Rpt*Angstrom-beta0.1Kinv-Blocks40000-Passes200-System2-p-H2O-e0vsbeads* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [0.15,0.15,0.15,0.15,0.15,0.15,0.15,0.15,0.15,0.15]
* self.step       = [0.15,0.15,0.15,0.12,0.12,0.12,0.12,0.12,0.12,0.12]
* self.level      = [   1,   2,   2,   2,   2,   3,   3,   3,   3,   3]

Analysis incomplete: Skipped data from the beginning - 0, 20000, 30000, 35000. 

#### 1. 1. 2 **Initial configuration**

* ` Lattice spacing is 10.0 Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

`MC Blocks=10,000`

`MC Pass=200`

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

`/work/tapas/nonlinear-rotors/PIGS-TransAndRotDOFs-Rpt10.0Angstrom-beta0.1Kinv-Blocks10000-Passes200-System2-p-H2O-e0vsbeads* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [0.15,0.15,0.15,0.15,0.15,0.15,0.15,0.15,0.15,0.15]
* self.step       = [0.15,0.15,0.15,0.12,0.12,0.12,0.12,0.12,0.12,0.12]
* self.level      = [   1,   2,   2,   2,   2,   3,   3,   3,   3,   3]

Analysis incomplete: Skipped data from the beginning - 0, 5000. It can be published.

***

### 1. 2. Energy vs tau at fixed beta = 0.2 K-1

**Initial configuration**

* ` Lattice spacing is 2.8 Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100] `

`MC Blocks=40,000`

`MC Pass=200`

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

`/work/tapas/nonlinear-rotors/PIGS-TransAndRotDOFs-Rpt2.8Angstrom-beta0.2Kinv-Blocks40000-Passes200-System2-p-H2O-e0vsbeads* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1 ]
* self.step       = [0.1, 0.1, 0.12,0.12,0.12,0.12,0.12,0.12,0.12,0.12]
* self.level      = [  1,   1,    1,   1,   2,   2,   2,   2,   2,   3]

Analysis incomplete: Skipped data from the beginning - 0, 20000, 30000, 35000. 

***

### 1. 3. Energy vs tau at fixed beta = 0.05 K-1

**Initial configuration**

* ` Lattice spacing is 6.0 Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

`MC Blocks=10,000`

`MC Pass=500`

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

`/work/tapas/nonlinear-rotors/PIGS-TransAndRotDOFs-Rpt6.0Angstrom-beta0.05Kinv-Blocks10000-Passes500-System2-p-H2O-e0vsbeads* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2]
* self.step       = [0.15, 0.15, 0.15, 0.12, 0.1, 0.1, 0.08, 0.08, 0.08, 0.08, 0.06, 0.06, 0.06, 0.06, 0.06]
* self.level      = [2,2,3,3,3,3,4,4,4,4,5,5,5,5,5]

Analysis incomplete: Skipped data from the beginning - 0, 5000. Final results are shown for preskip 0. Note - simulation for the beads 161 diverged.

***

