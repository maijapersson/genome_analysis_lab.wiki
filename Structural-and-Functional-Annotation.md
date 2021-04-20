## Method
To do a structural and functional annotation I used Prokka v.1.12. The analysis was made using the following command:

`$ prokka --outdir analyses/02_annotation/prokka --prefix annotation analyses/01_genome_assembly/assembly.contigs.fasta`

In the command I specify the output directory, prefix of the prokka resulting files and also the fasta file with my contigs from the assembly. After running this command I viewed the .gff file alongside the assembly.contigs.fasta file using IGV. 

## Result

_Table 1: Results in summaized text file from prokka. Shows number of coding sequences, tRNA sequences and rRNA sequences._
| Prokka result |  |
| --- | --- |
| CDS | 2620 |
| rRNA | 6 |
| tRNA | 49 |



## Discussion