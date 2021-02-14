
## 1. List of simulations for 2-_p_-H2O: **q-TIP4P/F** potential and experimental rotational A, B, C constants

Rotational constants used for a water molecule are given below 

``A = 27.877 cm-1``
``B = 14.512 cm-1``
``C = 9.285 cm-1``

We have performed the simulations on **q-TIP4P/F** model potential. In our code we use **caleng_qtip4p_rigid.f/caleng_qtip4p_rigid_matt.f /caleng_qtip4p_rigid_spec_geometry.f** subroutine.

**Expectation values are estimated at the last MC Pass in MC simulations.**

***

### 2. 1. Energy vs tau at fixed beta = 0.05 K-1

**Initial configuration**

* ` Lattice spacing is 6.0 Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

`MC Blocks=20,000`

`MC Pass=200`

Data stored in **tapas@graham.computecanada.ca**

* `/scratch/tapas/nonlinear-rotors/PIGS-TransAndRotDOFs-Rpt6.0Angstrom-beta0.05Kinv-Blocks20000-Passes200-System2-p-H2O-e0vsbeads* `

Note - The simulation for the bead 161 is diverged.


* `/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-params-matt-TransAndRotDOFs-Rpt6.0Angstrom-beta0.05Kinv-Blocks20000-Passes200-System2-p-H2O-e0vsbeads* `


* `/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-spec-geometry-TransAndRotDOFs-Rpt6.0Angstrom-beta0.05Kinv-Blocks20000-Passes200-System2-p-H2O-e0vsbeads* `

Note - The simulation for the bead 181 is diverged.

In this case, I have performed 1) MolecularMove; 2) Bisection move; and 3) Naive move (rnorm() is used to generate positions randomly) for the end beads. I prefer this one for the publication.

Note - The simulation for the bead 201 is diverged.

Current status: **Completed**

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans = [0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2]
* self.step       = [0.15, 0.15, 0.15, 0.12, 0.1, 0.1, 0.08, 0.08, 0.08, 0.08, 0.06, 0.06, 0.06, 0.06, 0.06]
* self.level      = [2,2,3,3,3,3,4,4,4,4,5,5,5,5,5]

Analysis incomplete: Skipped data from the beginning - 0. Final results are shown for preskip 0. 

***

