## Method
To do a structural and functional annotation I used **Prokka v.1.12**. The analysis was made using the following command:

`$ prokka --outdir analyses/02_annotation/prokka --prefix annotation analyses/01_genome_assembly/assembly.contigs.fasta`

In the command I specify the output directory, prefix of the prokka resulting files and also the fasta file with my contigs from the assembly. After running this command I viewed the .gff file alongside the assembly.contigs.fasta file using IGV. 

To count the number of hypothetical protein I used the following command:

`$ grep "hypothetical protein" annotation.tsv | wc -l`

## Result

_Table 1: Results from prokka text file. Shows number of coding sequences, repeat-regions, tRNA, rRNA and tmRNA sequences._
| Prokka results |  |
| --- | --- |
| CDS | 2620 |
| rRNA | 6 |
| tRNA | 49 |
| tmRNA | 1 |
| repeat-region | 1 |

The results in Table 1 can be compared to the annotation results from the article. They annotated 2541 genes in total; 6 rRNA genes, 48 tRNA genes, 1 tmRNA gene and 2486 protein encoding genes. The results from my annotation also show that 1147 out of 2620 coding sequences was marked as hypothetical proteins.

![annotation_igv](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/02_annotation/annotation.PNG)

_Figure 1: A short sequence from the annotation visualization using IGV. The figure shows 5 different protein sequences, some which are hypothetical proteins, e.g NDLFIHCL_01324 and some which has been annotated with names and functions, like acrA._

## Discussion
The number of coding genes that was annotated is about 80 more than in the paper. The number of coding sequences is also a lot higher than RNA sequences of different kinds. The number of hypothetical protein were 1147, which is a bit less then half of all coding sequences. This could either depend on the database not containing all information needed to annotate the function and name of these genes. Another factor that might have affected the results is the design of the prodigal algorithm (used by Prokka) e.g. how it decides on which open reading frames to use etc.

In Figure 1 we can also see that most of the genome is made up of coding sequences i.e. there is no "spaces" inbetween genes. This is what I whould expect since this is a prokaryote genome. 

For further analysis it would be interesting to make a custom database with the genomes from strains closely related to _L.ferriphilum_. This could perhaps decrease the numbers of hypothetical proteins in the annotation. 