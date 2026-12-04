# FraB wild-type apo-dimer — Boltz-2 model

True wild-type FraB (Salmonella enterica deglycase, UniProt V7IWJ0, 325 aa) apo-dimer predicted with Boltz-2 v2.2.1 on Tamarind Bio, 4 December 2026 (job `ca653017-0fcf-4d1a-85ec-afec9ac9ab8b`; 5 samples, 3 recycles). Both chains are the full 325-residue sequence including the C-terminal tail (313–325), which is deleted in the 9OTR crystal structure.

## Model

- `FraB_WT_apo-dimer_Boltz2_model0.pdb` — best of 5 models (highest confidence)

## Confidence (model 0)

| metric | value |
|---|---|
| confidence_score | 0.975 |
| pTM | 0.979 |
| ipTM | 0.971 |
| complex pLDDT | 0.976 |

All 5 models are near-identical in confidence (0.974–0.975). Core Cα RMSD vs the 9OTR crystal structure: 0.93 Å.

## What the model shows

- Closed conformation: Glu214–His230 ~7.2 Å on both active sites (matches the AlphaFold 3 closed prediction, not the open ~22 Å form).
- The C-terminal tail is present in both chains (mean pLDDT 96.5) and drapes over the active site: Tyr325's ring sits ~7 Å from the catalytic His230.
- The Tyr325 carboxylate is ~12 Å from the phosphate pocket (Thr83), so this model does **not** support the structures-paper hypothesis that the Y325 carboxylate binds the substrate phosphate.

## Load it in PyMOL-WASM

In the PyMOL command line:

```
load https://raw.githubusercontent.com/Walnosimaj/frab-wt-boltz2/main/FraB_WT_apo-dimer_Boltz2_model0.pdb
```

Boltz-2 is MIT-licensed; the input is the public UniProt V7IWJ0 sequence.

## Docked complex — Matcha rank 1 (consensus pose)

- `frab_6pfasp_complex_wt_rank1.pdb` — 6-phosphofructose-aspartate docked into the WT dimer by Matcha on Tamarind Bio (job `8f3dd5a8-24e9-47ad-8850-9dce95327fb6`, 4 Dec 2026; 60 poses, blind docking). Composite score −14.91 (best of all Matcha arms); dual contact Glu214(A) 2.88 Å + His230(B) 3.21 Å; PandaMap 22 interactions across 13 residues, score −6.02. Ligand is HETATM F6A, chain L. Tail contacts: Arg317(A) ionic 3.63 Å, Trp321(A) alkyl-π; Tyr325 does not contact the ligand.

Load it in PyMOL-WASM:

```
load https://raw.githubusercontent.com/Walnosimaj/frab-wt-boltz2/main/frab_6pfasp_complex_wt_rank1.pdb
```
