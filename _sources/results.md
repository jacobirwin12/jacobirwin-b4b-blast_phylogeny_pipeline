# Results

The pipeline completed for both test inputs, human hemoglobin subunit beta mRNA (NM_000518, blastn) and protein (NP_000509, blastp), with and without a taxonomic filter. These four runs occurred on 20 December 2026 within the provided Jupyter Notebook on the University of Nebraska Lincoln's Holland Computing Center servers. Each run produced a hit file (XML), a FASTA file of 11 sequences (the query plus 10 hits), an alignment (with the console output stored), and a tree (with the console output stored as well as 9 IQ-TREE-produced files). All 15 files are stored within a unique, run-specific folder. The resulting tree is printed to the console and is created from a Newick string stored in the .contree file.

| Input | Program | Database | Filter | Hits requested | Hits retained | Discarded by local check | 
|---|---|---|---|---|---|---|
| NM_000518 | blastn | core_nt | None | 50 | 10 | 7 | 
| NM_000518 | blastn | core_nt | Primates | 250 | 10 | 7 | 
| NP_000509 | blastp | clustered_nr | None | 50 | 10 | 2 | 
| NP_000509 | blastp | clustered_nr | Primates | 149 | 10 | 7 | 

Table 3. Filtering statistics from four complete pipeline runs.
&emsp;

## blastn-created Phylogenetic Trees

![Unfiltered NM_000518 blastn pipeline output](figures/Unfiltered-NM_000518.png)
Figure 4. Unfiltered NM_000518 blastn pipeline view with resulting phylogenetic tree.

![Filtered by Primates  NM_000518 blastn pipeline output](figures/Primate-Filtered-NM_000518.png)
Figure 5. Filtered by Primates NM_000518 blastn pipeline view with resulting phylogenetic tree.

Both the filtered and unfiltered blastn runs produced the same phylogenetic tree. This is to be expected since all of the top ten hits of the unfiltered tree are already primates. Looking to the trees, neither are rooted and they have multiple polytomies. This is due to low bootstrap values that resulted in the collapse of branches. Both trees have roughly equivalent bootstrap values at each position. Branch collapse occurred in the Pan clade as well as the Pan, Homo clade with the Gorilla branch being well supported (avg 97.5 between trees). 

When compared to the reference primate tree from Perelman et al. (2011), it correctly groups the Hominidae family (Pan, Homo, Gorilla) together with the proper Gorilla relationship to Pan and Homo. However, the pipeline was unable to determine the relationship between the two Pan and one Homo sequences. It correctly grouped the Hylobatidae family (Symphalangus and Hylobates) together. The remaining sequences are from the Cercopithecidae family, and the unrooted tree leaves the relationship between these species ambiguous. This family is much larger and has undergone more speciation than either the Hominidae and Hylobatidae families. These three families are still closely related and it may make it difficult to choose an outgroup.

## blastp-created Phylogenetic Trees
&emsp;
![Unfiltered NP_000509 blastp pipeline output](figures/Unfiltered-NP_000509.png)
Figure 6. Unfiltered NP_000509 blastp pipeline view with resulting phylogenetic tree.

![Filtered by Primates NP_000509 blastp pipeline output](figures/Primate-Filtered-NP_000509.png)
Figure 7. Filtered by Primates NP_000509 blastp pipeline view with resulting phylogenetic tree.

The blastp runs produced phylogenetic trees that were largely different than each other as well as the blastn runs. Without filtering by primates, the blastp phylogenetic tree contains nine other mammals and one bacterium. Homo sapiens are grouped with Mandrillus, the only other primate in the tree. The remaining species are outside of the scope of the primate reference tree.

The primate-filtered blastp run was unable to recover any of the complete groups established within the reference primate tree from Perelman et al. (2011). In this tree, Homo groups with Mandrillus, a relationship that was seen in the unfiltered tree. Pongo, Pan, and Papio form an unresolved group, which is joined by Saguinus. Otolemur and Eulemur group together, followed by Propithecus. Lemur does not group with these three. Based on the reference tree, Homo should have grouped with Pan and Pongo and Mandrillus should have grouped closer to Papio. Overall, this tree maintains some of the well-supported relationships from the reference tree, but it does not correctly group some of the species.
