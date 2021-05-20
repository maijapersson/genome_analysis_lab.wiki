## 2021-04-09
* Organized my folders for analyses, code and data. Then I added a tree structure image in the project plan to show the basic data organization.
* Submitted genome assembly batch job, the software canu was used and will run for approximetly 12 hours. 

## 2021-04-14
* The assembly was done so I could do the quality assesment. 
* First, I used quast and then I also used MUMmerplot to evaluate the assembly.
* I started writing the method and results section for the genome assembly and quality assesment. I also added some text about data storage in the project plan.

## 2021-04-15
* Used prokka to make a structural and functional annotation.

## 2021-04-20
* Used balstn to align the YSK genome with my contigs. From that, I retrived a dot plot which visualized the alignment of the sequences.
* I worked on my github wiki, creating a new page for the synteny comparison and also I filled in some more info in the genome assembly and annotation pages.
* I tried downloading ACT, however I could not run the program locally on my computer. If I have time over, I will try to run the program on Uppmax instead.

## 2021-04-23
* I used FastQC for checking the quality of the RNA-seq reads both before and after trimming. I also used Trimmomatic to do the trimming. This was only done on 2 file, not all 20 files. Instead of using my own trimmed files I will use the ones that was already available at uppmax. 

## 2021-04-28
* A script for the RNA mapping was done. I used bwa and samtools to get my files in .bam format.

## 2021-04-29
* I mapped the last 3 files using bwa. All .bam file are now in /proj/g2021012/nobackup/work/mape0100.
* I started writing the script for HTSeq but did not finish. For this, I cropped out the nucleotide sequences in the .gff file.   

Plan for next time: 
* Index .bam files using samtools. 
* Run htseq, one job per file.

## 2021-05-03
* I did the RNA counting using HTSeq. 
* I began trying out the differential expression analysis with DESeq. 

## 2021-05-19
* Completed the DESeq2 analysis. Selected the most differently expressed proteins and put the results in a table.
* Wrote discussions about the different analysis and results from them.

## 2021-05-20
* Wrote discussion on the trimming of RNA reads. 
