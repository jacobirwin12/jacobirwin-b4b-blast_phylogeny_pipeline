# Methods

This pipeline utilizes existing software packages and databases to streamline the phylogenetic analysis workflow. This includes accessions from NCBI RefSeq (NP_000509, NM_000518) that correspond to human hemoglobin subunit beta.

The first step of this pipeline validates and identifies the user's input using Entrez, NCBI's system for searching and retrieving records across databases, such as the nucleotide and protein sequences (Geer & Sayers, 2003). This identification returns taxonomical data that can then be used for filtering based on a specific group or taxon name. While filtering is not mandatory, it provides an option for users to get more specific phylogenetic information.

This input is then passed to BLAST to perform a homology search, comparing the input sequence to an entire database of sequences to find regions of local similarity (Altschul et al., 1990). BLAST provides users with many algorithms based on the input and database: blastn to compare nucleotide inputs to other nucleotide; blastp compares proteins to other proteins; blastx compares nucleotide inputs to proteins; tblastn compares proteins to nucleotides. This pipeline optimizes the use of these programs by first determining the type of input used (nucleotide or protein) and removing inapplicable programs, such as a nucleotide query within blastp. These BLAST queries are submitted through Biopython's qblast function, with blastn and tblastn queries against the core_nt database, and blastp and blastx against the clustered_nr database (Cock et al., 2009). The selected filter is also passed as an argument within this query.

Each query returns a list of the top 50 hits, which is then saved as an XML file and parsed. Initially, the intended implementation used BLAST+ because it runs locally and does not need to contact an external server (Camacho et al., 2009). However, this adds complexity to this pipeline because it requires users to download and maintain a database on their device. This decision is intended to minimize the steps required to set this pipeline up on a device. Once the pipeline has its list of top hits, the list is filtered to one hit per species to create a list of orthologs and paralogs.

Using Entrez efetch, the sequences for the list of orthologs and paralogs are retrieved to create the FASTA file. Both the BLAST searches and Entrez calls are made possibly by Biopython (Cock et al., 2009), which was introduced above. Biopython is a Python library that allows users to apply bioinformatic tools within Python, instead of through multiple different web pages and command-line programs.

Once these sequences are collected, they must be aligned before a tree can be built. This pipeline implements Muscle5 to create a multiple sequence alignment (MSA) of the selected orthologs and paralogs (Edgar, 2022). Muscle5 was chosen because it has creates an ensemble of MSAs with varying biases and averages them to reduce overall bias and improve accuracy. When tested on large sets of sequences, it has higher accuracy than ClustalOmega and MAAFT. This MSA is then passed to IQ-TREE v3, which constructs a phylogenetic tree using maximum likelihood (Wong et al., 2026). These tools quickly align sequences within the pipeline while also offering future scalability.

| Component | Version | Settings |
|---|---|---|
| Python | 3.11 | default settings | 
| Biopython | 1.89 | `qblast`, `Entrez.efetch`, `SeqIO` |
| BLAST (remote, NCBI) | searched 12/20/26 | blastn against core_nt, blastp against clustered_nr, 50 hits requested, defaults otherwise |
| MUSCLE | 5.3 | single alignment, default settings |
| IQ-TREE | 3.1.4 | 1,000 ultrafast bootstrap replicates, automatic model selection |

Table 2. Pipeline software and package versions with run parameters.

To test the pipeline, NM_000518 and NP_000509 were run without filtering and with filtering on primates. Each of these runs occurred on the same cluster on UNL's HCC. The above program versions correspond to the conditions for the HCC runs.
