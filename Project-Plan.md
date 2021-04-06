● What is the aim of your project? What question(s) do you want to answer with your
research?

In this project I will recreate some of the genome analyses made in the study: [Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilum](https://aem.asm.org/content/84/3/e02091-17). The purpose of the project is to create a complete genome of the bacterium; _Leptospirillum ferriphilum_ and to characterise it's behaviours and how it adapts to the environment which it lives in. _L. ferriphilum_ can oxidize iron in acidic and metal-rich environments and therefore, it is interesting to investigate it's biomining potential.

 _Questions to answer?_

## Analyses and methods
● What type of analyses will you perform in order to answer these questions? And in
which order? Which softwares will you use? Are there any time bottlenecks? If so,
can you identify any analyses that will require longer times?

### Genome assembly of PacBio reads and quality assessment
First, a complete genome of _L. ferriphilum_ will be assembled using PacBio sequence data from the study. For this, the sofware **Canu** will be used since it is appropriate for long-read data. To avoid problems with low quality reads the option "stopOnReadQuality" will be set to false when doing the assembly. This step will probably take the longest time to perform (~ 12 h) and therefore I will choose to make this analysis first and also use batch job to ensure that the analysis does not stop running when logged out of Uppmax. The assembly will then be evaluated using **QUAST**.

### Structural and functional annotation
For the structural and functional annotation of the genome, a sofware called **Prokka** will be used. 

### Synteny comparison 
A synteny comparison between the assembled genome and another strain genome ([YSK](https://www.ncbi.nlm.nih.gov/nuccore/NZ_CP007243.1)) will also be made. The comparison will be done using **blastn** and then the results will be visualized using **Artemis Comparison Tool (ACT)**.

### Reads preprocessing: trimming + quality check (before and after)
The first step will be to evaluate the quality of the RNA-sequence data from the study. This will be done by using **FastQC** and then the reads will be trimmed using **Trimmomatic**. According to the paper a file for adapters was used (TruSeq3-PE.fa) when running **Trimmomatic**. After the trimming is done, the quality of the reads will be checked one more time.

### Mapping and counting RNA-seq reads, and analysing differential expression.
After preprocessing the RNA-seq reads I will map and count the reads. BWA or Tophat

## Time plan
![time plan](https://github.com/maijapersson/genome_analysis_lab/blob/main/time.PNG)
● What is the time frame for your project? Can you define some time checkpoints for
when you should have finished certain analyses? When do you need to have finished
running all the softwares so you can start to analyze the data?

## Data handling and organization

● What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)

● How will you organize your data? (see “Project Organization”)