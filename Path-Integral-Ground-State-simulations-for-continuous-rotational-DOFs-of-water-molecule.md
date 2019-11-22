> Rotational constants used for a water molecule are given below 

> `A = 27.877 cm-1`
> `B = 14.512 cm-1`
> `C = 9.285 cm-1`

> We have performed the simulations on TIP4P/2005 model potential. In our code we use calling_tip4p_2005.f subroutine.

***

1. ### Simulations for N=11 at fixed tau = 0.001 K-1
**A set of nearest neighbouring distances -**

`r = [2.5, 3.0, 3.5, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0] Angstrom `
 
`P = [4, 6, 8, 10, 12, 14, 16, 18, 20, 30, 40, 50, 60, 70, 80, 90, 100] `

`MC Blocks=10,000`

`MC Pass=100`

### Expectation values are estimated at the last MC Pass in MC simulations.

### Data stored in graham

`/scratch/tapas/nonlinear-rotors/PIGS-TIP4P-2005-RotDOFs-RptrVALUEAngstrom-tau0.005Kinv-Blocks10000-Passes100-System2-p-H2O-e0vsbeads* !Done`

`/scratch/tapas/nonlinear-rotors/PIGS-TIP4P-2005-RotDOFs-RptrVALUEAngstrom-tau0.005Kinv-Blocks10000-Passes100-System10-p-H2O-e0vsbeads*`

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step = [0.3 for i in range(10)] r = [5.0, 6.0, 7.0, 8.0, 9.0, 10.0] Angstrom
* self.step = [0.2 for i in range(10)] r = [3.5, 4.0] Angstrom
* self.step = [0.15 for i in range(10)] r = 3.0 Angstrom
* self.step = [0.1 for i in range(10)] r = 2.5 Angstrom
* self.step = [0.07 for i in range(10)] r = 2.0 Angstrom

Analysis incomplete: Skipped data from the begining - 0, 10000, 15000. Final results are shown for preskip 0.