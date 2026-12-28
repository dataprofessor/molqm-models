# molqm model assets

The main molqm Python package downloads these files as needed and verifies their SHA-256 checksums. No separate Python package is required.

Seven compressed XGBoost models predict electronic properties. The fingerprint index supports similarity checks against 950,000 fitting molecules. Accuracy varies with molecular structure. Use caution with phosphorus, large molecules and dipole moments.

Derived from [PubChemQC B3LYP/6-31G*//PM6](https://doi.org/10.1021/acs.jcim.3c00899) by Maho Nakata and Toshiyuki Maeda (2023), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes include filtering, feature calculation, atomic energy referencing, model fitting and packing molecular fingerprints with PubChem IDs. No endorsement is implied.
