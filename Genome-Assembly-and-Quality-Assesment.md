## Method
### Genome assembly
The assembly was created using the program canu which was accessed through Uppmax. To run the program the bioinfo-tools module was loaded as well as the program, canu version 2.0. Then the assembly started by using the following command:

`$ canu -p assembly -d analyses/01_genome_assembly/ genomeSize=3m -pacbio data/raw_data/DNA_raw_data/ERR2028*`

Since the estimated running time was 12 hours the command was submitted as a batch job where 2 cores where requested.

### Quality assesment
To analyze the quality of the assembly I first used the program called quast by running this command:

`$ quast.py -o analyses/01_genome_assembly/quality_quast -R data/raw_data/reference/OBMB01.fasta --threads 1 analyses/01_genome_assembly/assembly_canu/assembly.contigs.fasta
`

Then, I also used MUMmer to create a plot of how the contigs aligned with the contigs from the paper. 

`$ mummer -b -c -mum data/raw_data/reference analyses/01_genome_assembly/assembly.contigs.fasta > analyses/01_genome_assembly/quality_quast/mummer.mums`

`$ mummerplot -R data/raw_data/reference -Q analyses/01_genome_assembly/assembly.contigs.fasta --png -p mummer analyses/01_genome_assembly/quality_quast/mummer.mums`

## Result
The result from the canu assembly generated 3 contigs with a total length of 2,658,624 bp. Out of the three contigs, one was considerbaly much longer than the other two. The longest contig was 2,571,483 bp long. This can be compared to the assembly results from the paper. They had 2 contigs, one contig with a length of 2,569,357 bp and the other with a length of 41,141 bp.

![quality](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/01_genome_assembly/quality_quast/contig_comparison.PNG)

_Figure 1: One of the plots from the pdf report that showed the results from the quast analysis._

![mummerplot](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/01_genome_assembly/quality_quast/mummer.png)

## Discussion