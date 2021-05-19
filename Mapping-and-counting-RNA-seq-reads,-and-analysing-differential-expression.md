## Method
### Mapping
The mapping was done using **BWA**. [The script](https://github.com/maijapersson/genome_analysis_lab/blob/main/code/08_mapping_bwa.sh) was submitted as a batch job. First step of the mapping was to index the assembly.contigs.fasta file. Then, using _bwa mem_ the mapping was done and the .sam file was piped to _samtools view_ to create a .bam file. The .bam file was then sorted according to position using _samtools sort_. This resulted in 10 .sorted.bam files.

### Counting
To count the RNA reads I used **HTSeq**. The first step was to get rid of the nucleotide sequences in the .gff file from the prokka analysis. The line number in which the nucleotide sequence started was detected by using this command:

`$ grep -n FASTA analyses/02_annotation/prokka/annotation.gff`

With the results from _grep_ I used _head_ to transfer the protein information into a new file.

`$ head --lines=2681 analyses/02_annotation/prokka/annotation.gff > analyses/04_mapping_counting/annotation_wo_ns.gff`

Since the study had to different cultures of _L.ferriphilum_, one where the bacterium were growing in continous culture and one in batch culture. From the experiment they got RNA-seq counts from 3 of the continous cultures and from 2 of the batch cultures. In the metadata it seems that each culture have two .fastq.gz files, which concludes in 10 files.

Before using HTSeq I indexed the .sorted.bam files by using _samtools index_ which resulted in .bai files.

For the HTSeq analysis I first used the .sorted.bam files corresponding to the continous culture to do the couting and then I did the counting for the batch culture. Each file was submitted as a separate batch job and [the script](https://github.com/maijapersson/genome_analysis_lab/blob/main/code/09_counting_htseq.sh) outputs one .txt file with the counting results for each file.

### Differential expression analysis
For this, the R-package **DESeq2** was used. The code for the analysis was done on Uppmax, [the script](https://github.com/maijapersson/genome_analysis_lab/blob/main/code/10_deseq.R) with the R-code _generated two plots_.

## Result
![ma plot](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/05_diff_exp/deseq_plots/ma_plot.png)

_Figure 1: Ma-plot without shrinkage._

![ma plot shrink](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/05_diff_exp/deseq_plots/ma_plot_shrink.png)

_Figure 2: Ma-plot with shrinking._

Table 1: Table of 10 proteins/genes that hade the highest difference in gene expression between batch and continuous cultures.


## Discussion