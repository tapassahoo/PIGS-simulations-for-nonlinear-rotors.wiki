## 1. List of simulations for 2-_p_-H2O: TIP4P/2005 and experimental A, B, C rotational constants.

Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **TIP4P/2005** model potential. In our code we use **caleng_tip4p_2005.f** subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

***

### 1. 1. Energy vs beta at fixed tau = 0.001 K-1

**Initial configuration**

* ` Lattice spacing is 6.0 Angstrom `
 
`P = [4, 6, 8, 10, 14, 20, 30, 40, 50, 60, 70, 80, 90, 100] `

`MC Blocks=10,000`

`MC Pass=500`

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

* `/work/tapas/nonlinear-rotors/PIGS-COM-and-Bisection-moves-TransAndRotDOFs-Rpt6.0Angstrom-tau0.001Kinv-Blocks10000-Passes500-System2-p-H2O-e0vsbeads* ` 

In the above simulations, I have performed 1) MolecularMove; 2) Bisection move. So the end beads are not updated. 

* `/work/tapas/nonlinear-rotors/PIGS-TransAndRotDOFs-Rpt6.0Angstrom-tau0.001Kinv-Blocks10000-Passes500-System2-p-H2O-e0vsbeads* `

Here I have performed 1) MolecularMove; 2) Bisection move; and 3) Naive move (using uniform distribution) for the end beads. It gives correct number.

* `/work/tapas/nonlinear-rotors/PIGS-COM-Bisection-Norm-moves-TransAndRotDOFs-Rpt6.0Angstrom-tau0.001Kinv-Blocks10000-Passes500-System2-p-H2O-e0vsbeads* `

Here I have performed 1) MolecularMove; 2) Bisection move; and 3) Naive move (using rnorm()) for the end beads. I prefer it for the publication.

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [2.0, 0.6, 0.5, 0.5, 0.4, 0.4, 0.3, 0.2, 0.2, 0.2, 0.2, 0.15, 0.12, 0.12]
* self.step       = [0.1 for i in range(20)]
* self.level      = [1, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3]

Analysis incomplete: Skipped data from the beginning - 0, 5000, 7000, 8000. 

***

## 2. List of simulations for 2-_p_-H2O: q-TIP4P/F and experimental A, B, C rotational constants.

Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **q-TIP4P/F** model potential. In our code we use **caleng_qtip4p_rigid.f** subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

***

### 2. 1. Energy vs beta at fixed tau = 0.001 K-1

**Initial configuration**

* ` Lattice spacing is 6.0 Angstrom `
 
`P = [4, 6, 8, 10, 14, 20, 30, 40, 50, 60, 70, 80, 90, 100] `

`MC Blocks=10,000`

`MC Pass=500`

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

* `/work/tapas/nonlinear-rotors/PIGS-qTIP4PF-TransAndRotDOFs-Rpt6.0Angstrom-tau0.001Kinv-Blocks10000-Passes500-System2-p-H2O-e0vsbeads* ` 

Here I have performed 1) MolecularMove; 2) Bisection move; and 3) Naive move (using rnorm()) for the end beads. I prefer it for the publication.

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [2.0, 0.6, 0.5, 0.5, 0.4, 0.4, 0.3, 0.2, 0.2, 0.2, 0.2, 0.15, 0.12, 0.12]
* self.step       = [0.1 for i in range(20)]
* self.level      = [1, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3]

Analysis incomplete: Skipped data from the beginning - 0, 5000, 7000, 8000. 

***

## 3. List of simulations for 2-_p_-H2O: q-SPC/Fw and experimental A, B, C rotational constants.

Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **q-SPC/Fw** model potential. In our code we use **caleng_qspcfw_rigid.f** subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

***

### 3. 1. Energy vs beta at fixed tau = 0.001 K-1

**Initial configuration**

* ` Lattice spacing is 6.0 Angstrom `
 
`P = [4, 6, 8, 10, 14, 20, 30, 40, 50, 60, 70, 80, 90, 100] `

`MC Blocks=10,000`

`MC Pass=500`

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

* `/work/tapas/nonlinear-rotors/PIGS-qspcfw-TransAndRotDOFs-Rpt6.0Angstrom-tau0.001Kinv-Blocks10000-Passes500-System2-p-H2O-e0vsbeads* ` 

Here I have performed 1) MolecularMove; 2) Bisection move; and 3) Naive move (using rnorm()) for the end beads. I prefer it for the publication.

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [2.0, 0.6, 0.5, 0.5, 0.4, 0.4, 0.3, 0.2, 0.2, 0.2, 0.2, 0.15, 0.12, 0.12]
* self.step       = [0.1 for i in range(20)]
* self.level      = [1, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3]

Analysis incomplete: Skipped data from the beginning - 0, 5000, 7000, 8000. 

***

