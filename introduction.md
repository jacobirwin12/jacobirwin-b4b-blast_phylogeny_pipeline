# Introduction

Bioinformatics is an interdisciplinary field that is influenced by biology, computer science, and mathematics. It is a growing field with a large number of tools that range in complexity. While these tools are supposed to make conducting research easier, they may be disregarded for being too difficult to use. According to Ahmad & Al-Senaidy (2013), some of the biggest challenges facing bioinformatic software development is that it must be user-friendly and developers need to have a background in bioinformatics to develop effective tools. When faced with a program that will require a significant time investment to learn, researchers may instead choose to not use them (Shachak et al., 2007). To create a program that researchers may actually use, it must be designed with the end-user in mind.

Through the development of a more user-friendly interface for an automated pipeline, this project works to lower this barrier to improve bioinformatic tool usage. The objective of this project was to build a pipeline that accepts a sequence or accession and returns a maximum-likelihood tree of one homolog per species, with optional taxonomic restriction of hits. Two important features of this project are informed by Ahmad & Al-Senaidy (2013) and Shachak et al. 2007: this automated pipeline will reduce the decisions that the user must make and it will provide early validation to ensure that inputs can be properly evaluated.

Fundamentally, this project streamlines a workflow that typically requires a research to navigated between both tools and file types. When creating a phylogenetic tree from one gene or sequence, the researcher must move between tools to search for homologs, then retrieve their sequences, and finally infer their relationships. Each of these steps presents multiple options and parameters that can discourage tool use.

## Challenges
One of the largest challenges presented by this project is the idea of seamlessly transitioning between file types and programs to ensure that users aren't required to do this instead. A common workflow consists of the following:                                                                                                
&emsp;
<img width="815" height="360" alt="Common_Phylogenetic_Workflow" src="https://github.com/user-attachments/assets/c14f82c0-1aa1-49fe-85d9-4dc802dab073" />

Figure 1. Diagram depicting a common phylogenetic analysis workflow with specific tools used.
&emsp;

This process has the user manually export data from one tool to another with room for error. In order to reduce this error and produce consistent results, my automated pipeline handles all of transmission of data and passes information from function to function. However, automation of this workflow presents these challenges:

<img width="815" height="424" alt="Challenges_with_Workflow" src="https://github.com/user-attachments/assets/7701746b-840a-498e-a694-0641e5b31306" />


Table 1. Challenges facing a common phylogenetic analysis workflow with automated pipeline implementation to address issues.
&emsp;

<img width="815" height="440" alt="Automated_Phylogenetic_Workflow" src="https://github.com/user-attachments/assets/b880c525-955c-49b9-a926-1d44a1116ec0" />

Figure 2. Diagram depicting updated, automated phylogenetic analysis workflow with specific tools used. Highlighted boxes indicate that user input is required at this step.
