# AKR1B1 Molecular Docking Study

Structure-based docking of Zopolrestat and 10 modified ligands into Human Aldose Reductase (AKR1B1, PDB: 2FZD) using AutoDock Vina — a computational drug design exercise.

---

## About

Human Aldose Reductase (AKR1B1) is a key enzyme in the polyol pathway implicated in diabetic complications including neuropathy, retinopathy, and nephropathy. This study performs a complete in silico docking workflow — receptor preparation, protocol validation, and systematic ligand modification — using the co-crystal structure of AKR1B1 with Zopolrestat (PDB: 2FZD, 1.79 Å resolution).

**Protein:** AKR1B1 &nbsp;|&nbsp; **PDB ID:** 2FZD &nbsp;|&nbsp; **Native Ligand:** Zopolrestat (ZOP) &nbsp;|&nbsp; **Docking Software:** AutoDock Vina v1.2.3

---

## Workflow

| Step | Description |
|------|-------------|
| 01 | Protein selection and justification (AKR1B1, PDB: 2FZD) |
| 02 | Receptor preparation — missing residues, alternate conformations, protonation states (pH 7.4) |
| 03 | Ligand preparation — Zopolrestat extracted, H added, Gasteiger charges, PDBQT format |
| 04 | Grid box definition centred on native ligand coordinates |
| 05 | Docking with AutoDock Vina (exhaustiveness=32, 9 modes) |
| 06 | Protocol validation — re-docking RMSD and cross-validation with known inhibitors |
| 07 | 10 ligand modifications designed and docked (≥5 improved, ≥1 detrimental) |

---

## Key Results

**Docking Validation**
- Re-docking RMSD: **1.43 Å** (threshold ≤ 2.0 Å) ✓
- Spearman ρ across 4 known inhibitors: **0.97** ✓

**Native Ligand**
- Zopolrestat Vina score: **−9.8 kcal/mol**

**Top Modified Ligands**

| Modification | Change | Score (kcal/mol) | ΔScore |
|---|---|---|---|
| M5 — C6-OH addition | New H-bond with Ser302 | −11.2 | −1.4 |
| M4 — F → CF3 | Enhanced hydrophobic contacts | −10.9 | −1.1 |
| M2 — Tetrazole bioisostere | Metabolically stable –COOH replacement | −10.7 | −0.9 |
| M10 — Core simplification | Removed N and S from bicyclic core | −6.8 | +3.0 (**DETRIMENTAL**) |

---

## Repository Contents

| File | Description |
|------|-------------|
| `AKR1B1_Docking_Report.pdf` | Full detailed report (8 sections, 11 tables) |
| `docking_output.zip` | AutoDock Vina config, docking log, results CSV, validation summary |

---

## Tools Used

| Tool | Purpose |
|------|---------|
| AutoDock Vina v1.2.3 | Molecular docking |
| AutoDockTools (ADT) 1.5.7 | Receptor & ligand PDBQT preparation |
| PyMOL 2.5 | Visualisation, heteroatom removal, interaction analysis |
| OpenBabel 3.1.1 | Ligand format conversion, 3D coordinate generation |
| UCSF Chimera 1.16 | Secondary visualisation, DockPrep cross-check |
| H++ Server | Protonation state assignment at pH 7.4 |
| CASTp Server | Binding site volume calculation |
| RDKit | Molecular property calculation and SMILES handling |

---

## Key Insight

The benzothiazine bicyclic core of Zopolrestat is indispensable for AKR1B1 binding — its removal (M10) causes a +3.0 kcal/mol penalty by abolishing critical π-stacking with Trp111 and H-bond interactions. Conversely, adding a hydroxyl at C6 (M5) unlocks a novel interaction with Ser302 not exploited by the native ligand, yielding the best docking score of −11.2 kcal/mol.
