Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **TIP4P/2005** model potential. In our code we use calling_tip4p_2005.f subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

Data stored in **graham.computecanada.ca**

Current status: **Running**

***


## 1. List of simulations for 2-_p_-H2O

### 1. 1. Energy vs tau at fixed beta = 0.1 K-1

**A set of nearest neighbouring distances -**

* `r = [2.4 - 4.0 in increment 0.1] Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200, 250, 300, 350, 400] `

* `r = [4.1 - 10.0 in increment 0.1] Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

`MC Blocks=40,000`

`MC Pass=200`

Current status: **Completed in graham.computecanada.ca**

`/scratch/tapas/nonlinear-rotors/PIGS-TransAndRotDOFs-Rpt**r**EAngstrom-beta0.1Kinv-Blocks40000-Passes200-System2-p-H2O-e0vsbeads* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step=[0.13,0.13,0.13,0.13,0.13,0.13,0.12,0.12,0.12,0.11,0.1,0.08,0.08,0.08,0.07,0.06,0.06,0.06,0.05]
**r = [2.4-2.5] Angstrom**

* self.step=[0.17,0.16,0.15,0.14,0.13,0.13,0.12,0.12,0.12,0.11,0.1,0.08,0.08,0.08,0.07,0.06,0.06,0.06,0.05]
**r = [2.6-3.0] Angstrom**

* self.step=[0.2,0.18,0.16,0.15,0.14,0.13,0.12,0.12,0.12,0.11,0.1,0.08,0.08,0.08,0.08,0.06,0.06,0.06,0.05]
**r = [3.1-3.4] Angstrom**

* self.step=[0.3,0.25,0.2,0.16,0.14,0.13,0.12,0.12,0.12,0.11,0.1,0.08,0.08,0.08,0.08,0.06,0.06,0.06,0.05]
**r = [3.5-4.0] Angstrom**

* self.step=[0.4,0.25,0.2,0.16,0.14,0.13,0.12,0.12,0.12,0.11,0.1,0.08,0.08,0.08,0.08,0.06,0.06,0.06,0.05]
**r = [4.1-10.0] Angstrom**

Analysis incomplete: Skipped data from the beginning - 0, 5000. Final results are shown for preskip 0.

***

### 1. 2. Energy vs tau at fixed beta = 0.2 K-1

**A set of nearest neighbouring distances -**

* `r = [8.0 - 10.0 in increment 0.1] Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

`MC Blocks=40,000`

`MC Pass=200`

Current status: **Completed in graham.computecanada.ca**

`/scratch/tapas/nonlinear-rotors/PIGS-RotDOFs-Rpt**r**Angstrom-beta0.2Kinv-Blocks10000-Passes100-System2-p-H2O-e0vsbeads* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1]
* self.step       = [0.1, 0.1, 0.12,0.12,0.12,0.12,0.12,0.12,0.12,0.12]
* self.level      = [1,1,1,1,2,2,2,2,2,3]


Analysis incomplete: Skipped data from the beginning - 0, 5000. Final results are shown for preskip 0.

***
