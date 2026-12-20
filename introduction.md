# Introduction

Bioinformatics is an interdisciplinary field that is influenced by biology, computer science, and mathematics. It is a growing field with a large number of tools that range in complexity. While these tools are supposed to make conducting research easier, they may be disregarded for being too difficult to use. According to Ahmad & Al-Senaidy (2013), some of the biggest challenges facing bioinformatic software development are that it must be user-friendly and developers need to have a background in bioinformatics to develop effective tools. When faced with a program that will require a significant time investment to learn, researchers may instead choose  not to use such tools (Shachak et al., 2007). To create a program that researchers may actually use, it must be designed with the end-user in mind.

Through the development of a more user-friendly interface for an automated pipeline, this project works to lower this barrier to improve bioinformatic tool usage. The objective of this project was to build a pipeline that accepts a sequence or accession and returns a maximum-likelihood tree of one homolog per species, with optional taxonomic restriction of hits. Two important features of this project are informed by Ahmad & Al-Senaidy (2013) and Shachak et al. (2007): this automated pipeline reduces the decisions that the user must make and it provides early validation to ensure that inputs can be properly evaluated.

Fundamentally, this project streamlines a workflow that typically requires a researcher to navigate between both tools and file types. When creating a phylogenetic tree from one gene or sequence, the researcher must move between tools to search for homologs, then retrieve their sequences, and finally infer their relationships. Each of these steps presents multiple options and parameters that can discourage tool use.

## Challenges

A core challenge of this project is moving data between tools and formats without user intervention. A common workflow consists of the following:                                                                                                
&emsp;
<img width="815" alt="Common_Phylogenetic_Workflow" src="https://github.com/jacobirwin12/jacobirwin-b4b-blast_phylogeny_pipeline/blob/main/figures/Common_Phylogenetic_Workflow.png" />

Figure 1. Diagram depicting a common phylogenetic analysis workflow with specific tools used.
&emsp;

This process has the user manually export data from one tool to another with room for error. In order to reduce this error and produce consistent results, my automated pipeline handles all of transmission of data and passes information from function to function. However, automation of this workflow presents these challenges:

<img width="815" alt="Challenges_with_Workflow" src="https://github.com/jacobirwin12/jacobirwin-b4b-blast_phylogeny_pipeline/blob/main/tables/Challenges_with_Workflow.png" />

Table 1. Challenges facing a common phylogenetic analysis workflow with automated pipeline implementation to address issues.
&emsp;

<img width="815" alt="Automated_Phylogenetic_Workflow" src="https://github.com/jacobirwin12/jacobirwin-b4b-blast_phylogeny_pipeline/blob/main/figures/Automated_Phylogenetic_Workflow.png" />

Figure 2. Diagram depicting updated, automated phylogenetic analysis workflow with specific tools used. Highlighted boxes indicate that user input is required at this step.

## Test Case

To test the pipeline, I used the vertebrate globin family as a case study, starting with human hemoglobin subunit beta (protein accession NP_000509; mRNA accession NM_000518). Hemoglobin (Hb) is a tetramer of two alpha and two beta subunits whose primary role is to transport oxygen from the lungs to peripheral tissues (Ahmed et al., 2020). I chose this gene because the globin family is a demanding test of ortholog retrieval. Alpha and beta globin are paralogs, and the family includes other members as well (Pillai et al., 2020). Because BLAST returns the closest homologs and not only orthologs, a globin query can retrieve paralogs. A tree of orthologs reflects the relationships among species, but paralogs add gene-duplication history, so the resulting gene tree may not match the species phylogeny.

I compared the tree generated from the human beta globin query with a published primate phylogeny (Perelman et al., 2011). The objective was to determine whether the pipeline recovers the accepted relationships among primate genera and to identify where it deviates.
