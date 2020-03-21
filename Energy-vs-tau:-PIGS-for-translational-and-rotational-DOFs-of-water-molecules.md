## 1. List of simulations for 2-_p_-H2O: **TIP4P/2005** potential and experimental rotational A, B, C constants

Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **TIP4P/2005** model potential. In our code we use **caleng_tip4p_2005.f** subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

***

### 1. 1. Energy vs tau at fixed beta = 0.05 K-1

**Initial configuration**

* ` Lattice spacing is 6.0 Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

`MC Blocks=10,000`

`MC Pass=500`

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

* `/work/tapas/nonlinear-rotors/PIGS-COM-and-Bisection-moves-TransAndRotDOFs-Rpt6.0Angstrom-beta0.05Kinv-Blocks10000-Passes500-System2-p-H2O-e0vsbeadsPIMC* `

Here the translational beads are updated by 1) MolecularMove for Centre of mass; 2) Bisection algorithm that is applicable for the central beads. This is wrong.

Note - The simulation for the bead 161 is diverged.

* `/work/tapas/nonlinear-rotors/PIGS-TransAndRotDOFs-Rpt6.0Angstrom-beta0.05Kinv-Blocks10000-Passes500-System2-p-H2O-e0vsbeads* `

Here I have performed 1) MolecularMove; 2) Bisection move; and 3) Naive move (position vector generated from the uniform random distribution) for the end beads. It gives correct number.

Note - The simulations for the beads 121 and 181 are diverged.

* `/work/tapas/nonlinear-rotors/PIGS-COM-Bisection-Norm-moves-TransAndRotDOFs-Rpt6.0Angstrom-beta0.05Kinv-Blocks10000-Passes500-System2-p-H2O-e0vsbeads* `

In this case, I have performed 1) MolecularMove; 2) Bisection move; and 3) Naive move (rnorm() is used to generate positions randomly) for the end beads. I prefer this one for the publication.

Note - The simulations for the bead 181 is diverged.

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2]
* self.step       = [0.15, 0.15, 0.15, 0.12, 0.1, 0.1, 0.08, 0.08, 0.08, 0.08, 0.06, 0.06, 0.06, 0.06, 0.06]
* self.level      = [2,2,3,3,3,3,4,4,4,4,5,5,5,5,5]

Analysis incomplete: Skipped data from the beginning - 0, 5000, 7000, 8000. Final results are shown for preskip 0. 

***

## 2. List of simulations for 2-_p_-H2O: **q-TIP4P/F** potential and experimental rotational A, B, C constants

Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **q-TIP4P/F** model potential. In our code we use **caleng_qtip4p_rigid.f** subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

***

### 2. 1. Energy vs tau at fixed beta = 0.05 K-1

**Initial configuration**

* ` Lattice spacing is 6.0 Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

`MC Blocks=10,000`

`MC Pass=500`

Data stored in **feynman.uwaterloo.ca**

* `/work/tapas/nonlinear-rotors/PIGS-qTIP4PF-TransAndRotDOFs-Rpt6.0Angstrom-beta0.05Kinv-Blocks10000-Passes500-System2-p-H2O-e0vsbeads* `

In this case, I have performed 1) MolecularMove; 2) Bisection move; and 3) Naive move (rnorm() is used to generate positions randomly) for the end beads. I prefer this one for the publication.

Note - The simulation for the bead 201 is diverged.

Current status: **Completed**

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2]
* self.step       = [0.15, 0.15, 0.15, 0.12, 0.1, 0.1, 0.08, 0.08, 0.08, 0.08, 0.06, 0.06, 0.06, 0.06, 0.06]
* self.level      = [2,2,3,3,3,3,4,4,4,4,5,5,5,5,5]

Analysis incomplete: Skipped data from the beginning - 0, 5000, 7000, 8000. Final results are shown for preskip 0. 

***

## 3. List of simulations for 2-_p_-H2O: **q-SPC/Fw** potential and experimental rotational A, B, C constants

Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **q-SPC/Fw** model potential. In our code we use **caleng_qspcfw_rigid.f** subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

***

### 3. 1. Energy vs tau at fixed beta = 0.05 K-1

**Initial configuration**

* ` Lattice spacing is 6.0 Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

`MC Blocks=10,000`

`MC Pass=500`

Data stored in **feynman.uwaterloo.ca**

* `/work/tapas/nonlinear-rotors/PIGS-qspcfw-TransAndRotDOFs-Rpt6.0Angstrom-beta0.05Kinv-Blocks10000-Passes500-System2-p-H2O-e0vsbeads* `

In this case, I have performed 1) MolecularMove; 2) Bisection move; and 3) Naive move (rnorm() is used to generate positions randomly) for the end beads. I prefer this one for the publication.

Current status: **Completed**

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2]
* self.step       = [0.15, 0.15, 0.15, 0.12, 0.1, 0.1, 0.08, 0.08, 0.08, 0.08, 0.06, 0.06, 0.06, 0.06, 0.06]
* self.level      = [2,2,3,3,3,3,4,4,4,4,5,5,5,5,5]

Analysis incomplete: Skipped data from the beginning - 0, 5000, 7000, 8000. Final results are shown for preskip 0. 

***

