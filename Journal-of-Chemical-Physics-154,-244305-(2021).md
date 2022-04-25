
1. The name of the article is 

- [x] [A path integral ground state approach for asymmetric top rotors with nuclear spin symmetry: Application to water chains](https://doi.org/10.1063/5.0053051)

2. The name of the directory on my MacBook Pro is
```
/Users/tsahoo/academic-project/outputs/results-of-pigs/
```

3. All the information for the data files used in the Journal of Chemical Physics 154,244305 (2021) are given below.

- [x] 

4. Names of the files that are obtained from the simulations are enumerated below.

Rotational constants used for a water molecule are given below 

```
A = 27.877 <img src="https://latex.codecogs.com/svg.latex?\Large&space;x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" title="\Large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" />


B = 14.512 cm-1
C = 9.285 cm-1
```

## 1. List of simulations for 2-_p_-H2O

We have performed the simulations on **q-TIP4P/F** model potential. In our code we use caleng_qtip4p_rigid.f subroutine.

### 1. 1. Energy vs tau at fixed beta = 0.1 K-1

Current status: **Complete**

Data are stored in **graham.computecanada.ca** for r = [2.7-10.0] Angstrom

Data are stored in **cedar.computecanada.ca** for r = [2.5,2.52,2.54,2.56,2.58,2.6,2.62,2.64,2.66,2.68,2.75] Angstrom

**A set of nearest neighbouring distances -**

* `r = [2.5,2.52,2.54,2.56,2.58,2.6,2.62,2.64,2.66,2.68,2.75] Angstrom `

`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

* `r = [2.7 - 5.0 in increment 0.1] Angstrom `

* `r = [5.0 - 10.0 in increment 0.2] Angstrom `

`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140] `

`MC Blocks=20,000`

`MC Pass=200`

`/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-RotDOFs-Rpt*Angstrom-beta0.1Kinv-Blocks20000-Passes200-System2-p-H2O-e0vsbeads* `

`/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-RotDOFs-Rpt*Angstrom-beta0.1Kinv-Blocks40000-Passes400-System2-p-H2O-e0vsbeads* `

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

Analysis incomplete: Skipped data from the beginning - 0, 10000, 15000. Final results are shown for preskip 0.

***

### 1. 2. Energy vs tau at fixed beta = 0.2 K-1

Current status: **Complete**

Data are stored in **cedar.computecanada.ca**

**A set of nearest neighbouring distances -**

* `r = [7.0 - 10.0 in increment 0.2] Angstrom `

`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140] `

`MC Blocks=20,000`

`MC Pass=200`

`/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-RotDOFs-Rpt*Angstrom-beta0.2Kinv-Blocks20000-Passes200-System2-p-H2O-e0vsbeads* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step=* self.step=[2.0, 0.4, 0.3, 0.25, 0.20, 0.20, 0.18, 0.15, 0.15, 0.15, 0.14, 0.12, 0.10, 0.10, 0.10]
**r = [7.0-10.0] Angstrom**

Analysis incomplete: Skipped data from the beginning - 0, 10000, 15000. Final results are shown for preskip 0.

***

## 2. List of simulations for 11-_p_-H2O

We have performed the simulations on **q-TIP4P/F** model potential. In our code we use caleng_qtip4p_rigid.f subroutine.

### 2. 1. Energy vs tau at fixed beta = 0.1 K-1

Current status: **Resubmitted** for r = [2.7-10.0] Angstrom

Current status: **Submitted** for r = [2.5-2.6] Angstrom

Data are stored in **graham.computecanada.ca** for r = [2.7-10.0] Angstrom

Data are stored in **cedar.computecanada.ca** for r = [2.5,2.52,2.54,2.56,2.58,2.6,2.62,2.64,2.66,2.68,2.75] Angstrom

**A set of nearest neighbouring distances -**

* `r = [2.5,2.52,2.54,2.56,2.58,2.6,2.62,2.64,2.66,2.68,2.75] Angstrom `

`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

* `r = [2.7 - 5.0 in increment 0.1] Angstrom `

* `r = [5.0 - 10.0 in increment 0.2] Angstrom `

`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140] `

`MC Blocks=20,000`

`MC Pass=200`

`/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-RotDOFs-Rpt*Angstrom-beta0.1Kinv-Blocks20000-Passes200-System11-p-H2O-e0vsbeads81* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step=[0.13,0.13,0.13,0.13,0.13,0.13,0.12,0.12,0.12,0.11,0.1,0.08,0.08,0.08,0.07,0.06,0.06,0.06,0.05]
**r = [2.4-2.5] Angstrom**

* self.step=[0.17,0.16,0.15,0.14,0.13,0.13,0.12,0.12,0.12,0.11,0.1,0.08,0.08,0.08,0.07,0.06,0.06,0.06,0.05]
**r = [2.6-3.0] Angstrom**

* self.step=[0.2,0.18,0.16,0.15,0.14,0.13,0.12,0.12,0.12,0.11,0.1,0.08,0.08,0.08,0.08,0.06,0.06,0.06,0.05]
**r = [3.1-3.4] Angstrom**

* self.step=[0.3,0.25,0.2,0.16,0.14,0.13,0.12,0.12,0.12,0.11,0.1,0.08,0.08,0.08,0.08,0.06,0.06,0.06,0.05]
**r = [3.5-3.9] Angstrom**

* self.step=[0.4,0.25,0.2,0.16,0.14,0.13,0.12,0.12,0.12,0.11,0.1,0.08,0.08,0.08,0.08,0.06,0.06,0.06,0.05]
**r = [4.0-10.0] Angstrom**

Analysis incomplete: Skipped data from the beginning - 0, 5000. Final results are shown for preskip 0.

***

### 2. 2. Energy vs tau at fixed beta = 0.2 K-1

Current status: **Submitted**

Data are stored in **cedar.computecanada.ca**

**A set of nearest neighbouring distances -**

* `r = [7.0 - 10.0 in increment 0.2] Angstrom `

`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140] `

`MC Blocks=20,000`

`MC Pass=200`

`/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-RotDOFs-Rpt*Angstrom-beta0.2Kinv-Blocks20000-Passes200-System11-p-H2O-e0vsbeads* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step=* self.step=[2.0, 0.4, 0.3, 0.25, 0.20, 0.20, 0.18, 0.15, 0.15, 0.15, 0.14, 0.12, 0.10, 0.10, 0.10]
**r = [7.0-10.0] Angstrom**

Analysis incomplete: Skipped data from the beginning - 0, 10000, 15000. Final results are shown for preskip 0.

***

## 3. List of simulations for 2-_p_-H2O but second rotor is fixed

We have performed the simulations on **q-TIP4P/F** model potential. In our code we use caleng_qtip4p_rigid.f subroutine.

### 3. 1. Energy vs tau at fixed beta = 0.1 K-1

Current status: **Completed**

Data are stored in **graham.computecanada.ca** for r = [2.7-10.0] Angstrom

Data are stored in **cedar.computecanada.ca** for r = [2.5,2.52,2.54,2.56,2.58,2.6,2.62,2.64,2.66,2.68,2.75] Angstrom

**A set of nearest neighbouring distances -**

* `r = [2.5,2.52,2.54,2.56,2.58,2.6,2.62,2.64,2.66,2.68,2.75] Angstrom `

`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 160, 180, 200] `

* `r = [2.7 - 5.0 in increment 0.1] Angstrom `

* `r = [5.0 - 10.0 in increment 0.2] Angstrom `

`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140] `

`MC Blocks=20,000`

`MC Pass=200`

`/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-one-rotor-fixed-cost-1-moribs-pimc-RotDOFs-Rpt*Angstrom-beta0.1Kinv-Blocks20000-Passes200-System2-p-H2O-e0vsbeadsPIMC* `

**`Euler angles are kept fixed at [phi=0, cos(theta)=-1, chi=0] for the second rotor through out the simulations. `**

`/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-one-rotor-fixed-cost1-moribs-pimc-RotDOFs-Rpt*Angstrom-beta0.1Kinv-Blocks20000-Passes200-System2-p-H2O-e0vsbeadsPIMC* ` 

**`Euler angles are kept fixed at [phi=0, cos(theta)=1, chi=0] for the second rotor through out the simulations. `**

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

Analysis incomplete: Skipped data from the beginning - 0, 10000, 15000. Final results are shown for preskip 0.

***

### 3. 2. Energy vs tau at fixed beta = 0.2 K-1

Current status: **Completed**

Data are stored in **cedar.computecanada.ca**

**A set of nearest neighbouring distances -**

* `r = [7.0 - 10.0 in increment 0.2] Angstrom `

`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140] `

`MC Blocks=20,000`

`MC Pass=200`

`/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-one-rotor-fixed-cost-1-moribs-pimc-RotDOFs-Rpt*Angstrom-beta0.2Kinv-Blocks20000-Passes200-System2-p-H2O-e0vsbeadsPIMC* `

**`Euler angles are kept fixed at [phi=0, cos(theta)=-1, chi=0] for the second rotor through out the simulations. `**

`/scratch/tapas/nonlinear-rotors/PIGS-qTIP4P-one-rotor-fixed-cost1-moribs-pimc-RotDOFs-Rpt*Angstrom-beta0.2Kinv-Blocks20000-Passes200-System2-p-H2O-e0vsbeadsPIMC* ` 

**`Euler angles are kept fixed at [phi=0, cos(theta)=1, chi=0] for the second rotor through out the simulations. `**

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step=* self.step=[2.0, 0.4, 0.3, 0.25, 0.20, 0.20, 0.18, 0.15, 0.15, 0.15, 0.14, 0.12, 0.10, 0.10, 0.10]
**r = [7.0-10.0] Angstrom**

Analysis incomplete: Skipped data from the beginning - 0, 10000, 15000. Final results are shown for preskip 0.

***

 