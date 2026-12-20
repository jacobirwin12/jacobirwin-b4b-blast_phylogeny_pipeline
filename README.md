# Automated BLAST-to-Phylogeny Pipeline

A Python pipeline that takes a protein or nucleotide sequence (or an NCBI accession), retrieves its closest
homologs with remote BLAST, optionally restricts hits to a chosen taxonomic group, keeps one sequence per
species, aligns them with MUSCLE, and builds a maximum-likelihood tree with IQ-TREE.

**Published report:** https://jacobirwin12.github.io/jacobirwin-b4b-blast_phylogeny_pipeline/

Author: Jacob Irwin, University of Nebraska Omaha — BIOL 4160 Bioinformatics for Biologists, December 2026

## Repository contents

| Path | Contents |
|---|---|
| `notebook/` | Analysis notebook and pipeline script |
| `python/` | Pipeline script in .py format |
| `data/` | BLAST XML output, unaligned and aligned FASTA, tree files |
| `figures/`, `tables/` | Figures and tables used in the report |
| `*.md`, `_config.yml`, `_toc.yml` | Jupyter Book source for the report |
| `environment.yml` | Package and tool versions |

## Rerunning the analysis

```bash
conda env create -f environment.yml
conda activate b4b
jupyter lab notebook/
```

The pipeline needs internet access (NCBI Entrez and BLAST) and an email address set in the notebook.
Remote BLAST searches can take several minutes.

## Rebuilding the book

```bash
jupyter-book build .
```
