## Method
The synteny comparison was made between a previously available genome of _L. ferriphilum_ from a strain called YSK and the [assembly](https://github.com/maijapersson/genome_analysis_lab/wiki/Genome-Assembly-and-Quality-Assesment) which I made. Using **blastn**, I aligned the assembly.contigs.fasta file with the YSK genome. Blastn was used through the web interface for this analysis.

## Result
The blastn search resulted in 92.82% sequence identity between the YSK strain and contig 1 from my assembly. Contig 2 and 3 had no similarity to YSK. A dot plot was also generated.

![synteny_ysk](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/02_annotation/dot_plot_ysk.png)

_Figure 1: Alignment result between the YSK genome (NCBI Reference Sequence: NZ_CP007243.1) and contig 1. The YSK genome is shown along the y-axis and contig 1 along the x-axis of the dot plot._

## Discussion
The sequence identity between the YSK strain and contig 1 was high (92.82%). Figure 1 also visualizes the similarities between the sequences. However, at some places there seems to be inversions and also the size of the genomes are differing. One inversion that is easy to detect is the one in the area between 1800K and 2M bp.