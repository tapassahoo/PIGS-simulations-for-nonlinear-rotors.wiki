## 1. List of simulations for 2-H2O

Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **qTIP4P/rigid** model potential. In our code, we use **caleng_qtip4p_rigid.f** subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

***

### 1. 1. Energy vs beta at fixed tau = 0.001 K-1

**Initial configuration**

* ` Lattice spacing is 6.0 Angstrom `
 
`P = [11, 21, 31, 41, 51, 61, 71, 81, 91, 101, 121, 141, 161, 181, 201] `

`MC Blocks=20,000`

`MC Pass=200`

Data stored in **tapas@graham.comoutecanada.ca**

Current status: **Completed**

* `/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-RotBeads11-TransAndRotDOFs-Rpt6.0Angstrom-tau0.001Kinv-Blocks20000-Passes200-System2H2O-e0vsbeads* ` 

* `/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-RotBeads21-TransAndRotDOFs-Rpt6.0Angstrom-tau0.001Kinv-Blocks20000-Passes200-System2H2O-e0vsbeads* ` 

Here I have performed 1) MolecularMove; 2) Bisection move; and 3) Naive move (using rnorm()) for the end beads. 

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans  = [0.5, 0.4, 0.3, 0.2, 0.2, 0.2, 0.2, 0.15, 0.12, 0.12, 0.11, 0.11, 0.09, 0.09, 0.08]
* self.level       = [3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3]
* self.step        = [0.1 for i in range(20)]
                
Analysis incomplete: Skipped data from the beginning - 0, 10000. 


Final results - Energy vs beta

`/home/tapas/ResultsOfPIGS/PIGS-qTIP4P-RotBeads11-TransAndRotDOFs-Rpt6.0Angstrom-Energy-vs-beta-fixed-tau0.001Kinv-Blocks20000-Passes200-System2H2O-preskip*-postskip0.txt`

`/home/tapas/ResultsOfPIGS/PIGS-qTIP4P-RotBeads21-TransAndRotDOFs-Rpt6.0Angstrom-Energy-vs-beta-fixed-tau0.001Kinv-Blocks20000-Passes200-System2H2O-preskip*-postskip0.txt`

***

### 1. 2. Energy vs beta at fixed tau = 0.002 K-1

**Initial configuration**

* ` Lattice spacing is 6.0 Angstrom `
 
`P = [11, 21, 31, 41, 51, 61, 71, 81, 91, 101, 121, 141, 161, 181, 201] `

`MC Blocks=20,000`

`MC Pass=200`

Data stored in **tapas@graham.comoutecanada.ca**

Current status: **Completed**

* `/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-RotBeads11-TransAndRotDOFs-Rpt6.0Angstrom-tau0.002Kinv-Blocks20000-Passes200-System2H2O-e0vsbeads* ` 

* `/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-RotBeads21-TransAndRotDOFs-Rpt6.0Angstrom-tau0.002Kinv-Blocks20000-Passes200-System2H2O-e0vsbeads* ` 

Here I have performed 1) MolecularMove; 2) Bisection move; and 3) Naive move (using rnorm()) for the end beads. 

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans  = [0.5, 0.4, 0.3, 0.2, 0.2, 0.2, 0.2, 0.15, 0.12, 0.12, 0.11, 0.11, 0.09, 0.09, 0.08]
* self.level       = [3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3]
* self.step        = [0.1 for i in range(20)]
                
Analysis incomplete: Skipped data from the beginning - 0, 10000. 


Final results - Energy vs beta

`/home/tapas/ResultsOfPIGS/PIGS-qTIP4P-RotBeads11-TransAndRotDOFs-Rpt6.0Angstrom-Energy-vs-beta-fixed-tau0.002Kinv-Blocks20000-Passes200-System2H2O-preskip*-postskip0.txt`

`/home/tapas/ResultsOfPIGS/PIGS-qTIP4P-RotBeads21-TransAndRotDOFs-Rpt6.0Angstrom-Energy-vs-beta-fixed-tau0.002Kinv-Blocks20000-Passes200-System2H2O-preskip*-postskip0.txt`

***
