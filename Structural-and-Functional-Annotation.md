## Method
To do a structural and functional annotation I used Prokka v.1.12. The analysis was made using the following command:

`$ prokka --outdir analyses/02_annotation/prokka --prefix annotation analyses/01_genome_assembly/assembly.contigs.fasta`

In the command I specify the output directory, prefix of the prokka resulting files and also the fasta file with my contigs from the assembly. After running this command I viewed the .gff file alongside the assembly.contigs.fasta file using IGV. 

## Result

_Table 1: Results in summarized text file from prokka. Shows number of coding sequences, tRNA sequences, rRNA sequences and tmRNA sequences._
| Prokka results |  |
| --- | --- |
| CDS | 2620 |
| rRNA | 6 |
| tRNA | 49 |
| tmRNA | 1 |

The results in Table 1 can be compared to the annotation results from the article. They annotated 2541 genes in total; 6 rRNA genes, 48 tRNA genes, 1 tmRNA gene and 2486 protein encoding genes.

![annotation_igv](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/02_annotation/annotation.PNG)

## Discussion