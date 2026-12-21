# References and Summary

## Summary

Bioinformatics tools are powerful, but researchers often avoid them when they are difficult to learn or require moving data between several programs and file formats (Ahmad & Al-Senaidy, 2013; Shachak et al., 2007). A common example is building a phylogenetic tree from a single query sequence. It requires a research to run a BLAST search, filter the hits by hand, retrieve and reformat the sequences, align them, and then infer a tree. This project addressed that fragmentation by building a Python pipeline that accepts a sequence or NCBI accession and returns a maximum-likelihood tree with one homolog per species, with optional restriction of hits to a chosen taxonomic group.

The pipeline validates the input, retrieves the record through Entrez, and submits a remote BLAST search through Biopython. It then filters the hits, keeping the first hit per species and checking each hit's lineage against the chosen taxon. Sequences are aligned with Muscle5 and trees are inferred with IQ-TREE v3, using ultrafast bootstrap support and automatic model selection. I tested it on human hemoglobin subunit beta, with nucleotide (NM_000518) and protein (NP_000509) queries, with and without a Primate filter, and compared the resulting trees with the primate phylogeny of Perelman et al. (2011).

The pipeline ran from input to tree for both query types. The nucleotide searches returned only primate hits, so the filter did not change the result, and the tree recovered groupings within the Hominidae and Hylobatidae families (with some branch collapse). The protein searches were harder. The unfiltered search returned mostly non-primate mammals and one bacterial record, and a few records with extra residues inflated the alignment from 147 to 437 columns. NCBI's server-side Primates filter still returned non-primate hits within the protein search, but the local lineage check removed them. Once filtered, however, seven of the ten hits were epsilon-globin paralogs, and the tree grouped by gene more than by species.

Together, these results show that automating the workflow is feasible and that taxonomic restriction can be added without extra manual steps. They also show that retrieving close homologs is not the same as retrieving orthologs. A taxon filter narrows which species appear but cannot tell paralogs from orthologs, and bit-score ranking alone favors records with extra sequence. Researchers using top BLAST hits for phylogenetics should therefore treat the tree as a gene-family tree unless orthology has been checked.

This study has limits. It used one gene and one query organism, the benchmark comparison was qualitative, remote BLAST results varied between runs, and usability was not evaluated with users. Future work will add further validation with other gene families, additional filtering parameters, and the development of a standalone GUI. Another important validation that will take place is whether the pipeline actually reduces the time and effort needed by users compared with manual workflows.


## References
Ahmad, T., & Al-Senaidy, A. M. (2013). Software tools in bioinformatics: A survey on the importance and issues faced in implementation. Global Engineers & Technologists Review, 3(3), 6–10. https://www.researchgate.net/publication/262186037_Software_tools_in_Bioinformatics_A_survey_on_the_importance_and_Issues_faced_in_implementation

Ahmed, M. H., Ghatge, M. S., & Safo, M. K. (2020). Hemoglobin: Structure, function and allostery. Subcellular Biochemistry, 94, 345-382. https://doi.org/10.1007/978-3-030-41769-7_14

Altschul, S. F., Gish, W., Miller, W., Myers, E. W., & Lipman, D. J. (1990). Basic local alignment search tool. Journal of Molecular Biology, 215(3), 403–410. https://doi.org/10.1016/S0022-2836(05)80360-2

Camacho, C., Coulouris, G., Avagyan, V., Ma, N., Papadopoulos, J., Bealer, K., & Madden, T. L. (2009). BLAST+: Architecture and applications. BMC Bioinformatics, 10, Article 421. https://doi.org/10.1186/1471-2105-10-421

Cock, P. J. A., Antao, T., Chang, J. T., Chapman, B. A., Cox, C. J., Dalke, A., Friedberg, I., Hamelryck, T., Kauff, F., Wilczynski, B., & de Hoon, M. J. L. (2009). Biopython: Freely available Python tools for computational molecular biology and bioinformatics. Bioinformatics, 25(11), 1422-1423. https://doi.org/10.1093/bioinformatics/btp163

Edgar, R. C. (2022). Muscle5: High-accuracy alignment ensembles enable unbiased assessments of sequence homology and phylogeny. Nature Communications, 13, Article 6968. https://doi.org/10.1038/s41467-022-34630-w

Geer, R. C., & Sayers, E. W. (2003). Entrez: Making use of its power. Briefings in Bioinformatics, 4(2), 179-184. https://doi.org/10.1093/bib/4.2.179

Hoang, D. T., Chernomor, O., von Haeseler, A., Minh, B. Q., & Vinh, L. S. (2018). UFBoot2: Improving the ultrafast bootstrap approximation. Molecular Biology and Evolution, 35(2), 518–522. https://doi.org/10.1093/molbev/msx281

Kalyaanamoorthy, S., Minh, B. Q., Wong, T. K. F., von Haeseler, A., & Jermiin, L. S. (2017). ModelFinder: Fast model selection for accurate phylogenetic estimates. Nature Methods, 14, 587–589. https://doi.org/10.1038/nmeth.4285

Perelman, P., Johnson, W. E., Roos, C., Seuánez, H. N., Horvath, J. E., Moreira, M. A. M., Kessing, B., Pontius, J., Roelke, M., Rumpler, Y., Schneider, M. P. C., Silva, A., O’Brien, S. J., & Pecon-Slattery, J. (2011, March 17). A molecular phylogeny of living primates. PLOS Genetics. https://journals.plos.org/plosgenetics/article?id=10.1371%2Fjournal.pgen.1001342 

Pillai, A. S., Chandler, S. A., Liu, Y., Signore, A. V., Cortez-Romero, C. R., Benesch, J. L. P., Laganowsky, A., Storz, J. F., Hochberg, G. K. A., & Thornton, J. W. (2020). Origin of complexity in haemoglobin evolution. Nature, 581(7809), 480-485. https://doi.org/10.1038/s41586-020-2292-y

Shachak, A., Shuval, K., & Fine, S. (2007). Barriers and enablers to the acceptance of bioinformatics tools: A qualitative study. Journal of the Medical Library Association, 95(4), 454-458. https://doi.org/10.3163/1536-5050.95.4.454

Wong, T. K. F., Ly-Trong, N., Ren, H., Demotte, P., Banos, H., Roger, A. J., Susko, E., Bielow, C., De Maio, N., Goldman, N., Hahn, M. W., dos Reis, M., Vinh, L. S., Huttley, G., Lanfear, R., & Minh, B. Q. (2026). IQ-TREE 3: Phylogenomic inference software using complex evolutionary models. Molecular Biology and Evolution, Article msag117. https://doi.org/10.1093/molbev/msag117
