# intvar_assets
This repository holds the assets for the intvar.protatlas.org system.

the deployment structure in the server is:

```
backend/data/releases/
├── proteome.parquet          # Protein records and sequences
├── proteome.tsv              # Downloadable tabular equivalent
├── domain.parquet            # Pfam and SMART domain annotations
├── domain.tsv
├── pair.parquet              # Protein interactions and interface residues
├── pair.tsv
├── variant.parquet           # Variant Effect Predictor annotations
├── variant.csv
├── survival.csv              # Clinical and mutation records for survival analysis
├── scores/
│   ├── P62310.txt            # Per-residue predictions for each protein
│   ├── P35269.txt
│   └── A6NJR5.txt
└── bcif/
    ├── P62310.pdb            # PDB structure
    ├── P62310.bcif           # BinaryCIF structure
    ├── P35269.pdb
    ├── P35269.bcif
    ├── A6NJR5.pdb
    └── A6NJR5.bcif
```
