In this project I will recreate some of the genome analyses made in the study: [Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilum](https://aem.asm.org/content/84/3/e02091-17). The purpose of the project is to create a complete genome of the bacterium; _Leptospirillum ferriphilum_ and to characterise it's behaviours and how it adapts to the environment which it lives in. _L. ferriphilum_ can oxidize iron in acidic and metal-rich environments and therefore, it is interesting to investigate it's biomining potential.

## Analyses and methods
The analyses will be made in the order which they are presented.

### Genome assembly of PacBio reads and quality assessment
First, a complete genome of _L. ferriphilum_ will be assembled using PacBio sequence data from the study. For this, the sofware **Canu** will be used since it is appropriate for long-read data. To avoid problems with low quality reads the option "stopOnReadQuality" will be set to false when doing the assembly. This step will probably take the longest time to perform (~ 12 h) and therefore I will choose to make this analysis first and also use batch job to ensure that the analysis continues when logged out of Uppmax. The qulity of the assembly will then be evaluated using **QUAST**, which will take around 15 minutes to run.

Using **MUMmerplot** I will compare my assembly with the assembly from the report.

### Structural and functional annotation
For the structural and functional annotation of the genome, a sofware called **Prokka** will be used. This analysis will take approximetly 5 minutes.

### Synteny comparison 
A synteny comparison between the assembled genome and another strain genome ([YSK](https://www.ncbi.nlm.nih.gov/nuccore/NZ_CP007243.1)) will also be made. The comparison will be done using **blastn** and then the results will be visualized using **Artemis Comparison Tool (ACT)**.

### Reads preprocessing: trimming + quality check (before and after)
The first step will be to evaluate the quality of the RNA-sequence data from the study. This will be done by using **FastQC** and then the reads will be trimmed using **Trimmomatic**. According to the paper a file for adapters was used (TruSeq3-PE.fa) when running **Trimmomatic**. After the trimming is done, the quality of the reads will be checked one more time. The running time for **Trimmomatic** will be around 15 min per file, and since there is 20 files the totalt time for the preprocessing will be around 5 hours.

### Mapping and counting RNA-seq reads, and analysing differential expression.
After preprocessing the RNA-seq reads they will be mapped and counted. **BWA** will be used for the mapping and the sofware will run for approximetly 5 h. For this analysis I will therefore also use a batch job. The counting of reads will be done using **HTSeq**, which will take around 8 hours. Then, for the differential expression anaysis the R-package **DESeq2** will be used. The installation of the package might take a while and therefore, I will begin the installation when I have submitted the BWA batch job. 

## Time plan
![time plan](https://github.com/maijapersson/genome_analysis_lab/blob/main/time_plan1.PNG)

## Data handling and organization
![data organization](https://github.com/maijapersson/genome_analysis_lab/blob/main/data_organization1.PNG)

The data is organized in to 3 main directories, one for all code, one for the results from the analyses and one data directory where all the data is kept.

Through the project I will handle PacBio data (DNA long reads) that are stored in a .fastq.gz format. This data is stored at uppmax and requires almost 10 Gb of space. The RNA-seq data is also stored at uppmax and requires around 25 Gb of space and the 20 RNA-seq files are also stored in .fastq.gz format. The amount of space needed to store the results from the analysis is not estimated at this point. 
