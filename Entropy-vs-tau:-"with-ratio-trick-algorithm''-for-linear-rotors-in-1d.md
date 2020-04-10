Rotational constants used for a HF molecule are given below 

``B = 20.561 cm-1``

We have performed the simulations on **dipole-dipole interaction potential**. In our code we use **PotFunc()** in mc_estim.cc.

**Expectation values are estimated at the last MC Pass in MC simulations.**

Data stored in **graham.computecanada.ca**

Current status: **Completed**

***

## 2. List of simulations for 8-HF

### 2. 1. Energy vs tau at fixed beta = 0.2 K-1

**A set of nearest neighbouring distances -**

* `r = [0.5 - 3.0 in increment 0.5] Angstrom `
 
`P = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100] `

`MC Blocks=20,000`

`MC Pass=100`

Current status: Submitted in **graham.computecanada.ca**

***

`/scratch/tapas/linear-rotors/ENT-RotDOFs-Rpt*Angstrom-beta0.2Kinv-Blocks20000-Passes100-System8HF-ParticleA[1-4]-e0vsbeads-EXTENDED_ENSMBL-WR-* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step=[2.0, 2.0, 2.0, 2.0, 1.5, 1.5, 1.5, 1.2, 1.1, 1.1] **r = [0.5-4.0] Angstrom**

Analysis incomplete: Skipped data from the beginning - 0, 50000. Final results are shown for preskip 0.

**output** `/home/tapas/ResultsOfENT/ENT-RotDOFs-Rpt10.05Angstrom-gFactor*-Entropy-vs-tau-fixed-beta0.2Kinv-Blocks80000-Passes100-System8HF-ParticleA4-EXTENDED_ENSMBL-WR-preskip*-postskip0.txt`

***

## 3. List of simulations for 16-HF

### 3. 1. Energy vs tau at fixed beta = 0.2 K-1

**A set of nearest neighbouring distances -**

* `r = [0.8 - 1.6 in increment 0.2] Angstrom `
 
`P = [10, 20, 30, 40] `

`MC Blocks=80,000`

`MC Pass=100`

Current status: Submitted in **graham.computecanada.ca**

***

`/scratch/tapas/linear-rotors/ENT-RotDOFs-Rpt*Angstrom-beta0.2Kinv-Blocks80000-Passes100-System16HF-ParticleA8-e0vsbeads-EXTENDED_ENSMBL-WOR-* `

**self.step in inputFile.py is a list of MC step size for angular DOFs.**

* self.step=[2.0, 2.0, 2.0, 2.0, 1.5, 1.5, 1.5, 1.2, 1.1, 1.1] **r = [0.5-4.0] Angstrom**

Analysis incomplete: Skipped data from the beginning - 0. Final results are shown for preskip 0.

**output** `/home/tapas/ResultsOfENT/ENT-RotDOFs-Rpt10.05Angstrom-gFactor*-Entropy-vs-tau-fixed-beta0.2Kinv-Blocks80000-Passes100-System16HF-ParticleA8-EXTENDED_ENSMBL-WOR-preskip*-postskip0.txt`

***


