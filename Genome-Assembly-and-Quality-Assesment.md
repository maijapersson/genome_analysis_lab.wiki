## Method
### Genome assembly
The assembly was created using the program canu which was accessed through Uppmax. To run the program the bioinfo-tools module was loaded as well as the program, canu version 2.0. Then the assembly started by using the following command:

`$ canu -p assembly -d analyses/01_genome_assembly/ genomeSize=3m -pacbio data/raw_data/DNA_raw_data/ERR2028*`

Since the estimated running time was 12 hours the command was submitted as a batch job where 2 cores where requested. The raw data used was the PacBio reads from the study. Which consisted of multiple .fastq.gz files starting with ERR2028. The prefix of the output files was specified after the -p tag and the output directory was specified after the -d tag.

### Quality assesment
To analyze the quality of the assembly I first used the program called **quast** by running this command:

`$ quast.py -o analyses/01_genome_assembly/quality_quast -R data/raw_data/reference/OBMB01.fasta --threads 1 analyses/01_genome_assembly/assembly_canu/assembly.contigs.fasta
`

In the command I specified the reference genome which was the resulting genome from the study, called OBMB01.fasta and the assembly file (assembly.contigs.fasta) inorder to make the comparison. 

Then, I also used **MUMmer** to create a plot of how my contigs aligned with the genome from the paper. 

`$ mummer -b -c -mum data/raw_data/reference analyses/01_genome_assembly/assembly.contigs.fasta > analyses/01_genome_assembly/quality_quast/mummer.mums`

`$ mummerplot -R data/raw_data/reference -Q analyses/01_genome_assembly/assembly.contigs.fasta --png -p mummer analyses/01_genome_assembly/quality_quast/mummer.mums`

For the MUMmer commands I specified the same reference genome and assembly file as for the quast command.

## Result
The result from the canu assembly generated 3 contigs with a total length of 2,658,624 bp. Out of the three contigs, one was considerbaly much longer than the other two. The longest contig was 2,571,483 bp long. This can be compared to the assembly results from the paper. They had 2 contigs, one contig with a length of 2,569,357 bp and the other with a length of 41,141 bp.

![quality](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/01_genome_assembly/quality_quast/contig_comparison.PNG)

_Figure 1: One of the plots from the [pdf report](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/01_genome_assembly/quality_quast/report.pdf) that showed the results from the quast analysis._

![mummerplot](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/01_genome_assembly/quality_quast/mummer.png)

_Figure 2: MUMmer-plot that shows the alignment between the reference genome and the contigs from my assembly._

## Discussion
The length of contig 1 (the longest contig) and the longest contig from the paper (reference) was pretty similar. The quast analysis aligned contig 1 to the longest contig from the paper with high similarity. In Figure 1 both lines, corresponding to those contigs, align with each other fully. Further, Figure 2 also shows that the refernce sequence and my assembly align to a high extent. There is a discontinuation in the figure which probably is caused by different starting points in the sequences. Figure 2 along with Figure 1 also shows that the smaller contigs doesent align with the reference genome. Since _L. ferriphilum_ is a bactrium I was expecting one contig corresponding to the one circular chromosome that bacteria have. Based on the one chromosome attribute, and that contig 1 was the only sequence matching with the refernce genome I will conclude that the genome assembly went well and that contig 1 can be used in other analyses as a _L. ferriphilum_ genome. 