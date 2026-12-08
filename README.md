# Comparative metabolic maps and project reports

Figure and report pages for two separate projects: the *Schizochytrium*
HS6 / #4 / #7 comparison, and the *Chlorella* sp. HS2 × ALE adaptive-laboratory-
evolution study. Everything here is a self-contained HTML page — no build step.

> **This repository is public, and the work is pre-publication.** Both
> manuscripts are in preparation and have not been peer reviewed. The genome
> assemblies are not yet deposited, so coordinates refer to assemblies without
> accessions. Numbers are provisional and may change. Please do not cite them as
> final, and contact the authors before building on them.

GitHub Pages is enabled for this repository, so these pages are also served as a
site; open `index.html` directly if you have the files.

## Contents

Despite the repository name, the two projects share this space. Worth knowing
before you navigate.

### *Schizochytrium* (HS6, #4, #7)

| Page | Contents |
|---|---|
| `figure1.html` | comparative metabolic map, HS6 vs *Schizochytrium* sp. #7 |
| `figure2.html` | regulatory and metabolic map, #4 (WT) vs HS6 |
| `report1.html` | HS6 vs #7 comparative genomics report |
| `report2.html` | HS6 vs #4 RNA-seq report |
| `report3.html` | HS6 vs #4 analytical reproducibility log |

### *Chlorella* (HS2, ALE, HS19)

| Page | Contents |
|---|---|
| `figure3.html` | genome structure and candidate stress genes, HS2 vs ALE |
| `report4.html` | complete project report |
| `report5.html` | HiFi genome assembly and variant report |
| `report6.html` | analytical methods report |
| `report7.html` | HS19 vs HS2 variant calling report |
| `report8.html` | genotype–phenotype working summary and methods |
| `chlorella/` | figure assets and a project index |

### Supplementary

`supplementary/temporal_trajectory_table.tsv`,
`supplementary/convergence_summary_upgraded.txt` and
`supplementary/sanger_primer_design_sequences.txt`.

## What is not here

Raw reads, genome assemblies and annotation files — too large for git, and they
belong in a sequence deposit rather than a repository.

## Reuse

Code is MIT ([`LICENSE`](LICENSE)); the figures, report pages and data files are
CC BY 4.0 ([`LICENSE-DATA`](LICENSE-DATA)). Sequencing accessions will be added after deposition.

Note the default branch of this repository is `master`, not `main`.
