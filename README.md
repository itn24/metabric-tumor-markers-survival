# METABRIC Tumor Markers and Survival Prediction

How well do classic breast-cancer tumor markers (ESR1/ER, PGR/PR, ERBB2/HER2,
MKI67/Ki-67, EGFR) predict overall survival in METABRIC, alone and on top of
clinical covariates?

## Approach

- Data downloaded directly from the public cBioPortal API (`brca_metabric`);
  no dataset file needs to be attached. Internet required, GPU not needed.
- Leakage-free preprocessing inside scikit-learn pipelines.
- Ablation: clinical-only vs markers-only vs clinical + markers.
- Cox Proportional Hazards vs Random Survival Forest, 5-fold CV on the
  training split and one locked 20% test set (Harrell C-index, IPCW C-index
  at 120 months, bootstrap CI).
- Prognostic drivers (CoxPH coefficients, RSF permutation importance) and
  Kaplan-Meier risk tertiles with cut-offs from out-of-fold training risk.

## Key result

In 1,979 patients (1,143 deaths), clinical variables carry most of the
prognostic signal (RSF CV C-index about 0.688). The five mRNA markers alone
discriminate modestly (about 0.590), and adding them to the clinical set
changes discrimination negligibly (about 0.689). Held-out risk tertiles still
separate survival clearly. See the executed notebook for exact numbers.

## Limitations

Single historical cohort, mRNA z-scores are not clinical IHC assays, NPI and
Claudin subtype already embed tumor biology in the clinical set, and overall
survival mixes cancer and other-cause mortality. Not a clinical decision tool.

## References

Curtis et al., Nature 2012 (doi:10.1038/nature10983); Pereira et al.,
Nat. Commun. 2016 (doi:10.1038/ncomms11479); Cerami et al., Cancer Discov.
2012; Gao et al., Sci. Signal. 2013; Ishwaran et al., Ann. Appl. Stat. 2008.
