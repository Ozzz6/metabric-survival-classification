# Data sources and setup

Download the input data from the upstream providers and comply with their access, attribution and reuse terms. Original raw inputs are not redistributed with this repository. The local `.gitignore` protects downloaded files.

## METABRIC processed data

- Source: [Zenodo record 4768795](https://doi.org/10.5281/zenodo.4768795), Raghad Alharbi, *Breast Cancer Gene Expression Profiles (METABRIC)* (2021).
- Download: [METABRIC_RNA_Mutation.csv](https://zenodo.org/records/4768795/files/METABRIC_RNA_Mutation.csv?download=1).
- Original research: Curtis et al. (2012), *Nature*, [doi:10.1038/nature10983](https://doi.org/10.1038/nature10983).
- Expected file: `data/METABRIC_RNA_Mutation.csv` (1,904 patient records).
- The exact source MD5 matches the Zenodo record: `403f3c05f2ee8bd4d403ac59e7396f16`.

The notebook also accepts a supported METABRIC archive via its `ARCHIVE_PATH` setting. Keep the original column names and do not publish rows or patient identifiers.

## Original input fingerprints (SHA-256)

| File | SHA-256 |
|---|---|
| `METABRIC_RNA_Mutation.csv` | `94c25875cf1a5055e71d4df4350f46a180d8b43f25312fda59b3ec39e4e74b6f` |

These hashes were computed from the original submitted files. Download links were located from the original provider records; files were not re-downloaded during this packaging pass.
