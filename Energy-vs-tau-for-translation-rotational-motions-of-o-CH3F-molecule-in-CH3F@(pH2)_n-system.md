Rotational constants of a CH3F molecule are given as  

``A = 5.1820 cm-1``
``B = 0.851794 cm-1``

We are carrying out the simulations on **pesch3fph2-180.pot** model potential. 

**Expectation values are estimated at the last MC Pass per each block.**

***

## 1. List of simulations for CH3F-p_H2

### 1. 1. Energy vs tau at fixed beta = 0.5 K^-1

**Initial configuration**

* ` Distance between the two COM is 6.0 Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

`MC Blocks=10,000`

`MC Pass=500`

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

`/work/tapas/nonlinear-rotors/PIGS-TransAndRotDOFs-Rpt6.0Angstrom-beta0.5Kinv-Blocks10000-Passes500-System1-o-CH3F-1-H2-e0vsbeads* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans_pH2=[1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0]

* self.level_ph2=[  1,  1,  2,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3,  3,  3,  3,  3,  3,  3,  3,  3,  3,  3]

* self.step_trans_CH3F=[0.8,0.8,0.5,0.5,0.4,0.4,0.4,0.4,0.4,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3]

* self.level_CH3F=[  1,  2,  2,  3,  3,  3,  3,  4,  4,  4,  4,  4,  4,  4,  4,  4,  4,  4,  4,  4,  4,  4,  4]

* self.step_rot_CH3F= [0.2,0.2,0.15,0.15,0.12,0.12,0.12,0.10,0.08,0.08,0.08,0.08,0.08,0.08,0.08,0.04]

_Final results are produced by skipping 0 and 50000 data points from the beginning. Final results have been published by excluding 50000 data points from the begining._


***

### 1. 2. Energy vs tau at fixed beta = 0.25 K^-1

**Initial configuration**

* ` Distance between the two COM is 6.0 Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

`MC Blocks=10,000`

`MC Pass=500`

Data stored in **feynman.uwaterloo.ca**

Current status: **Completed**

`/work/tapas/nonlinear-rotors/PIGS-TransAndRotDOFs-Rpt6.0Angstrom-beta0.25Kinv-Blocks10000-Passes500-System1-o-CH3F-1-H2-e0vsbeads* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step_trans_pH2=[1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,0.8,0.8,0.8,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0]

* self.level_ph2=[  1,  1,  2,  2,  3,  3,  3,  3,  3,  3,  4,  4,  4,  4,  4,  3,  3,  3,  3,  3,  3,  3,  3]

* self.step_trans_CH3F=[0.8,0.6,0.5,0.5,0.4,0.4,0.4,0.4,0.4,0.4,0.4,0.4,0.4,0.4,0.4,0.3,0.3,0.3,0.3,0.3,0.3,0.3,0.3]

* self.level_CH3F=[  2,  2,  3,  3,  4,  4,  4,  4,  4,  4,  5,  5,  5,  5,  5,  4,  4,  4,  4,  4,  4,  4,  4]

* self.step_rot_CH3F= [0.2,0.15,0.12,0.10,0.10,0.10,0.08,0.07,0.06,0.06,0.06,0.05,0.04,0.04,0.04,0.04]

_Final results are produced by skipping 0 and 50000 data points from the beginning. Final results have been published by excluding 50000 data points from the begining._

***

