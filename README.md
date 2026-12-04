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
