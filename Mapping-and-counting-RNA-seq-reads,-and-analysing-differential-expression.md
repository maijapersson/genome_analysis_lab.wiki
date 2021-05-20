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
For this, the R-package **DESeq2** was used. The code for the analysis was done on Uppmax, [the script](https://github.com/maijapersson/genome_analysis_lab/blob/main/code/10_deseq.R) with the R-code generated two plots and also a .html report with the results displayed in a table. From the report I picked out the 10 most differently expressed protein IDs. To identify the gene names I used the following command, where ID was replaced with the true ID:

`$ grep ID annotation.gff`


## Result
![ma plot](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/05_diff_exp/deseq_plots/ma_plot.png)

_Figure 1: Ma-plot without shrinkage._

![ma plot shrink](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/05_diff_exp/deseq_plots/ma_plot_shrink.png)

_Figure 2: Ma-plot with shrinking._

Table 1: Table of 10 proteins/genes with the highest difference in gene expression between batch and continuous cultures. I.e. the proteins with the highest and lowest log fold change values. The negative logFC values indicate that the batch culture had the higher expression and a positive value indicates that the continuous culture hade the higher expression.
| ID | Gene name | logFC | 
| --- | --- | --- |
| NDLIFHCL_01941 | sir (product=Sulfite reductase [ferredoxin]) | 5.250 |
| NDLIFHCL_02445 | hypothetical protein | 5.090 |
| NDLIFHCL_02442 | hypothetical protein | 5.070 |
| NDLIFHCL_02443 | hypothetical protein | 4.950 |
| NDLIFHCL_02441 | hypothetical protein | 4.730 |
| NDLIFHCL_00397 | aprB (product=Adenylylsulfate reductase subunit beta) | 4.540 |
| NDLIFHCL_00619 | hypothetical protein | -5.560 |
| NDLIFHCL_02480 | hypothetical protein | -5.540 |
| NDLIFHCL_02481 | cusB_3 (product=Cation efflux system protein CusB) | -5.030 |
| NDLIFHCL_02483 | cusA_2 (product=Cation efflux system protein CusA) | -4.870 |

## Discussion

In the study they came to a conclusion that "Adaptations of _Leptospirillum_
_ferriphilum_ to growth on chalcopyrite included the possibly enhanced
production of reducing power, reduced carbon dioxide fixation, as well as elevated
levels of RNA transcripts and proteins involved in heavy metal resistance, with special
emphasis on copper efflux systems." This conclusion is interesting to compare to the results presented in Table 1. It shows that two cation efflux system proteins (CusB and CusA) are much more expressed in the batch culture (chalcopyrite) than in continuous culture. These proteins are both involved in copper tolerance under anaerobic growth (1). Although these proteins are not mentioned by name in the article I can still conclude that my results align with the conclusion in the article.

For the other two protein in Table 1 that is not hypothetical (sir and aprB) I was not able to find any discussion about those in specific in the article. 

**However, aprB is a part of the Adenylylsulfate reductase enzyme which belongs to the family of oxidoreductases. In the article NADH-quinone oxidoreductase is mentioned as part of the energy conservation in _L. ferriphilum_.**

## References
(1) https://www.uniprot.org/uniprot/P77239 Retrived: 2021-05-19
