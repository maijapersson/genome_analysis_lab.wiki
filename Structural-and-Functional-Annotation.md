## Method
To do a structural and functional annotation I used **Prokka v.1.12**. The analysis was made using the following command:

`$ prokka --outdir analyses/02_annotation/prokka --prefix annotation analyses/01_genome_assembly/assembly.contigs.fasta`

In the command I specify the output directory, prefix of the prokka resulting files and also the fasta file with my contigs from the assembly. After running this command I viewed the .gff file alongside the assembly.contigs.fasta file using IGV. 

## Result

_Table 1: Results from prokka text file. Shows number of coding sequences, tRNA sequences, rRNA sequences and tmRNA sequences._
| Prokka results |  |
| --- | --- |
| CDS | 2620 |
| rRNA | 6 |
| tRNA | 49 |
| tmRNA | 1 |
| repeat-region | 1 |

The results in Table 1 can be compared to the annotation results from the article. They annotated 2541 genes in total; 6 rRNA genes, 48 tRNA genes, 1 tmRNA gene and 2486 protein encoding genes.

![annotation_igv](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/02_annotation/annotation.PNG)

_Figure 1: A short sequence from the annotation visualization using IGV. The figure shows 5 different protein sequences, some which are hypotetical proteins, e.g NDLFIHCL_01324 and some which has been annotated with names and functions, like acrA._

## Discussion