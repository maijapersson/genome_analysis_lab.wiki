## Method
### Mapping
The mapping was done using **BWA**. [The script](https://github.com/maijapersson/genome_analysis_lab/blob/main/code/08_mapping_bwa.sh) was submitted as a batch job.

### Counting
To count the RNA reads I used **HTSeq**. The first step was to get rid of the nucleotide sequences in the .gff file from the prokka analysis. The line number in which the nucleotide sequence started was detected by using this command:

`$ grep -n FASTA analyses/02_annotation/prokka/annotation.gff`

With the results from _grep_ I used _head_ to transfer the protein information into a new file.

`$ head --lines=2681 analyses/02_annotation/prokka/annotation.gff > analyses/04_mapping_counting/annotation_wo_ns.gff`

Since the study had to different cultures of _L.ferriphilum_, one where the bacterium were growing in continous culture and one in batch culture. From the experiment they got RNA-seq counts from 3 of the continous cultures and from 2 of the batch cultures. In the metadata it seems that each culture have two .fastq.gz files, which concludes in 10 files.

For the HTSeq analysis I am first using the .bam files corresponding to the continous culture to do the couting and then I will do the counting for the batch culture.

  

## Result

## Discussion