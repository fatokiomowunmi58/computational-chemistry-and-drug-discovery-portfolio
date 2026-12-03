# Molecular Docking and ADMET Assessment of Imine Derivatives Against *Schistosoma mansoni* HDAC8

## Project Overview

This project investigated the potential binding interactions and predicted pharmacokinetic and toxicity properties of six synthesized imine derivatives (1a–1f) against *Schistosoma mansoni* histone deacetylase 8 (SmHDAC8) using molecular docking, MM-GBSA binding-energy calculations and ADMET prediction.

The study used the SmHDAC8 crystal structure (PDB ID: **7P3S**, 1.55 Å resolution), which contains a co-crystallized benzohydroxamate inhibitor serving as the reference ligand.

The computational investigation aimed to identify promising interactions within the SmHDAC8 binding site and assess the drug-likeness and predicted ADMET profiles of the synthesized compounds.

## Objectives

- Evaluate the binding poses and docking scores of the synthesized imine derivatives against SmHDAC8.
- Estimate binding energies using MM-GBSA calculations.
- Assess predicted absorption, distribution, metabolism, excretion and toxicity (ADMET) properties.
- Identify compounds that may warrant further experimental investigation.

## Computational Methodology

### 1. Protein Preparation

The SmHDAC8 crystal structure (PDB: 7P3S) was prepared using the Protein Preparation Wizard in Schrödinger Maestro. Bond orders and hydrogen atoms were assigned, metal-related charges were adjusted, distant water molecules were removed, and protonation and tautomeric states were generated at pH 7.0. The hydrogen-bond network was optimized, followed by restrained minimization using the OPLS4 force field.

### 2. Receptor Grid Generation

A receptor grid was generated using the co-crystallized ligand binding site as the reference for defining the docking region.

### 3. Ligand Preparation

Six synthesized imine derivatives were drawn using ChemDraw. Their SMILES representations were exported and converted to SDF format using DataWarrior. LigPrep in Maestro was then used to prepare the ligands with the OPLS4 force field.

### 4. Molecular Docking

Molecular docking was performed using the Glide Extra Precision (XP) protocol. Redocking of the reference ligand produced an RMSD of **0.725 Å**.

### 5. MM-GBSA Calculations

Binding-energy estimates were obtained using the OPLS4 force field and the VSGB solvation model.

### 6. ADMET Prediction

The ADMET properties of the synthesized derivatives and reference ligand were evaluated using ADMETlab 3.0.

## Results and Discussion

### Molecular Docking Results

| Compound | Glide XP Docking Score (kcal/mol) |
|---|---:|
| Reference ligand | -8.810 |
| 1a | -7.408 |
| 1b | -6.849 |
| 1c | -6.961 |
| 1d | -6.878 |
| 1e | -6.298 |
| 1f | -6.977 |

Among the six synthesized derivatives, compound **1a** recorded the most favourable docking score (-7.408 kcal/mol). The reference ligand had a docking score of -8.810 kcal/mol.

### MM-GBSA Binding-Energy Results

| Compound | MM-GBSA Binding Energy (kcal/mol) |
|---|---:|
| Reference ligand | -74.81 |
| 1a | -55.59 |
| 1b | -50.84 |
| 1c | -60.83 |
| 1d | -55.36 |
| 1e | -55.00 |
| 1f | -61.41 |

Compound **1f** showed the most favourable MM-GBSA binding-energy estimate (-61.41 kcal/mol) among the synthesized derivatives, followed by compound 1c (-60.83 kcal/mol).

The difference between the docking-score and MM-GBSA rankings highlights the importance of interpreting these computational scoring methods independently.

### Protein–Ligand Interaction Analysis

The binding-site analysis identified hydrogen-bond, hydrophobic and aromatic interactions between the synthesized derivatives and SmHDAC8 residues.

Notable observations included:

- **Compound 1a:** Hydrogen-bond interactions with His142 and Tyr341, alongside hydrophobic contacts involving residues such as Phe151, Pro291 and Phe216.
- **Compound 1f:** A hydrogen bond with Gly150, several hydrophobic interactions, and aromatic interactions involving His292, His188, Phe215 and Phe216.
- **Compound 1c:** A hydrogen bond with Gly150 and additional hydrophobic and aromatic interactions involving residues including His188, His292 and Phe216.

His292 is particularly noteworthy because the corresponding residue in human HDAC8 is Met274. This structural difference is relevant when considering potential selectivity towards the parasite enzyme.

### ADMET Prediction

The predicted ADMET results are provided in `ADMET_results.csv`.

Key observations from the study included:

- Compounds 1a–1e satisfied the reported Lipinski criteria, whereas compound 1f did not.
- No PAINS alerts were reported for the six synthesized derivatives.
- All six derivatives were predicted to be CYP3A4 substrates.
- None was predicted to be a CYP2D6 substrate or inhibitor.
- Compounds 1d–1f were predicted to inhibit CYP3A4.
- All six synthesized derivatives returned positive AMES toxicity predictions.

The positive AMES predictions represent an important potential toxicity concern that requires further investigation.

## Key Findings

- Compound 1a recorded the most favourable docking score among the synthesized derivatives.
- Compound 1f produced the most favourable MM-GBSA binding-energy estimate.
- Interactions involving His292 highlight a potentially relevant structural feature of the parasite enzyme.
- ADMET predictions identified both favourable drug-likeness characteristics and potential toxicity liabilities.

## Tools and Software

- Schrödinger Maestro
- Glide XP
- LigPrep
- Protein Preparation Wizard
- OPLS4 force field
- VSGB solvation model
- ChemDraw
- DataWarrior
- ADMETlab 3.0

## Repository Structure

```text
Molecular-Docking-ADMET-SmHDAC8/
│
├── README.md
├── docking_scores.csv
├── mmgbsa_results.csv
├── ADMET_results.csv
└── SmHDAC8_Protein_Ligand_Interactions.png
```

## Limitations

This project presents computational findings and predicted properties. Docking scores and MM-GBSA estimates are not experimentally measured binding affinities, and predicted ADMET properties do not establish actual pharmacokinetic or toxicity outcomes.

Experimental enzyme inhibition, selectivity, cytotoxicity and toxicity studies are required to validate the computational findings. Original Maestro project files, prepared structures and docking figures are not included in this repository.

## Conclusion

This study demonstrates the application of structure-based molecular docking, MM-GBSA calculations and computational ADMET assessment in investigating synthesized imine derivatives against *Schistosoma mansoni* HDAC8. Compounds 1a and 1f showed notable results across different computational evaluation methods, providing a basis for further experimental investigation.
