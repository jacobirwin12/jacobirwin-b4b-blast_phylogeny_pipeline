# Results

The pipeline completed for both test inputs, human hemoglobin subunit beta mRNA (NM_000518, blastn) and protein (NP_000509, blastp), with and without a taxonomic filter. These four runs occurred on 20 December 2026 within the provided Jupyter Notebook on the University of Nebraska Lincoln's Holland Computing Center servers. Each run produced a hit file (XML), a FASTA file of 11 sequences (the query plus 10 hits), an alignment (with the console output stored), and a tree (with the console output stored as well as 9 IQ-TREE-produced files). All 15 files are stored within a unique, run-specific folder. The resulting tree is printed to the console and is created from a Newick string stored in the .contree file.

| Input | Program | Database | Filter | Hits requested | Hits retained | Discarded by local check | 
|---|---|---|---|---|---|---|
| NM_000518 | blastn | core_nt | None | 50 | 10 | 7 | 
| NM_000518 | blastn | core_nt | Primates | 250 | 10 | 7 | 
| NP_000509 | blastp | clustered_nr | None | 50 | 10 | 2 | 
| NP_000509 | blastp | clustered_nr | Primates | 149 | 10 | 7 | 

