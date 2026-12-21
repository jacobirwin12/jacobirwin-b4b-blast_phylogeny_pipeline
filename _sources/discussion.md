# Discussion
## Analysis of Results
Runs using blastn with NM_000518 resulted in the most accurate phylogenetic trees. Filtering based on primates did not ultimately change the output tree due to the top hits consisting of only primates. This is because they retrieved the exact same hit list. The automated pipeline was able to successfully infer the relationships between many of these species but collapsed some of the branches due to weak bootstrap values. The main thing that this tree is still missing is its root. Without a root, the tree forms a trifurcation at the base that is not useful to determine the direction of divergence.

Runs using blastp with NP_000509 resulted in trees that were largely variable. Without proper filtering, the blastp query pulled mostly non-primate mammals and even a bacterium. The MSA for the unfiltered tree reveals that the top hits turned a 147 amino acid query sequence into a 437-position alignment. The 437-column alignment for the unfiltered protein search is largely due to a few records that contain sequence beyond the globin domain rather than hits that align poorly. All ten retained hits aligned across essentially the full 147-residue query, so query coverage was high, but subject coverage was not. The Pteropus alecto record (363 residues) contained a second, partial copy of the globin with an unrelated segment. Other top hits include short sequences at the beginning that are not penalized by the BLAST algorithm. Since these additional segments are dissimilar from each other, this results in multiple large gaps that add up to 290 positions. This suggests that ranking by bit score alone is not sufficient for selecting sequences for phylogenetic inference. 

This emphasizes the utility of filtering by taxon, since this helps to restrict top hits to more similar species and thus more similar proteins. Once filtered by primates, the query sequence only contains 192 positions. While this does make the tree closer to the target, it still fails to properly group all of the species. This can be attributed to the fact that seven out of the top ten hits (excluding query sequence) are a paralog: hemoglobin subunit epsilon. Since this tree does not consist of orthologs, many of the groupings occur due to the alignment of the subunit epsilon sequence. Even the Mandrillus sequence that the query sequence groups with is a paralog (delta-like). 


| Input | Program | Database | Filter | Total Hits | Orthologs | Paralogs | 
|---|---|---|---|---|---|---|
| NM_000518 | blastn | core_nt | None | 10 | 10 | 0 | 
| NM_000518 | blastn | core_nt | Primates | 10 | 10 | 0 | 
| NP_000509 | blastp | clustered_nr | None | 10 | 7 | 3 | 
| NP_000509 | blastp | clustered_nr | Primates | 10 | 1 | 9 | 

Table 4. Ortholog and paralog comparison between four pipeline runs. Orthologs are considered sequences that include the word "beta" or "beta-like" in the description while the remaining sequences are paralogs.

This table illustrates why the blastn runs were able to much more successfully retrieve well-supported primate relationships. While the unfiltered blastp run aligned seven orthologs, the sequences were mostly non-primate. The high presence of paralogs resulted in grouping by the paralogous gene, excluding the query sequence. 
The Primates filter restricted the hits to primates but did not ultimately improve ortholog recovery. Of the ten filtered hits, only one was a beta globin, compared to seven in the unfiltered search (Table 4). Seven were epsilon globins, one was delta-like and one was "globin B2." These groupings likely reflect gene identity more than species history, and even the Mandrillus sequence that grouped with the query was a delta-like paralog. Near-identical primate beta globins did not appear among the top hits.

## Limitations and Issues

The major limitation of this project is that it has only been tested on one gene with 10 species besides the query sequence. 

Throughout the development of this pipeline, I ran into multiple issues with various components. For example, the pipeline would take a variable amount of time to run compared to traditional BLAST queries on the NCBI BLAST website. From there, working with multiple file types required me to become familiar with many packages and now I feel much more comfortable working with these tools.

One issue that I ran into in the development of the BLAST filter that still needs to be tackled is the presence of non-primate species in the top hits. When the primate taxon filter is selected and passed to the qblast function, it has returned species such as a cow, pig, and panda. These are unexplained instances that should not have made it past the primates filter. It instead required local filtering within the parse_blast_results() function to ensure that only primates make it through if the primate filter is selected. 

## Future Directions
I plan to continue to develop this project and work towards a more robust pipeline. Some of my anticipated future updates address complications that I've had throughout this project.
1. Testing on other genes
2. Quantitative benchmark analysis
3. Filtering based on subject and query coverage
4. Filtering based on top hit description to extract orthology status
5. Developing a graphic user interface (GUI) module for users to interact with
6. Swapping Phylo.read_ascii() to Phylo.read() to include bootstrap values
7. Option to work on BLAST+ for quicker responses and selective databases
