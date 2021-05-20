## Method
### Quality check before trimming
First, I did a quality check for one of the RNA-seq raw data files (ERR2036629_1.fastq.gz). The quality check was done using **FastQC**.

`$ fastqc -o analyses/03_preprocessing data/raw_data/RNA_raw_data/ERR2036629_1.fastq.gz `

### Trimming
The trimming of the RNA-seq reads was done using **Trimmomatic**. For the adapters, I used the file specified in the study; TruSeq3-PE.fa. And since they used paired end sequencing, two input files were specified (ERR2036629_1.fastq.gz and ERR2036629_2.fastq.gz). The four output files were also specified along with specification of lowest accepted quality (LEADING and TRAILING) and minimum length of reads after the other steps have been performed (MINLEN).

`$ java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -threads 2 data/raw_data/RNA_raw_data/ERR2036629_1.fastq.gz data/raw_data/RNA_raw_data/ERR2036629_2.fastq.gz analyses/03_preprocessing/ERR2036629_1P.fq.gz analyses/03_preprocessing/ERR2036629_1U.fq.gz analyses/03_preprocessing/ERR2036629_2P.fq.gz analyses/03_preprocessing/ERR2036629_2U.fq.gz ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10:2:keepBothReads LEADING:20 TRAILING:20 MINLEN:50
`

### Quality check after trimming
After doing the trimming I checked the quality of the output files from Trimmomatic by using FastQC again.

`$ fastqc -o analyses/03_preprocessing/ analyses/03_preprocessing/ERR2036629_1P.fq.gz analyses/03_preprocessing/ERR2036629_1U.fq.gz analyses/03_preprocessing/ERR2036629_2P.fq.gz analyses/03_preprocessing/ERR2036629_2U.fq.gz
`

## Result

![quality_before](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/03_preprocessing/fastqc_result_before.PNG)

_Figure 1: Quality results of the reads before trimming._


***


![quality_after](https://github.com/maijapersson/genome_analysis_lab/blob/main/analyses/03_preprocessing/fastqc_result_after.PNG)

_Figure 2: Quality results of the reads after trimming. This plot is from the output file ERR2036629_1P.fq.gz_

## Discussion
A comparison between Figure 1 and Figure 2 shows that the quality of the reads improved after using trimmomatic. Before trimming, there were many base pairs in the end of reads that had poor quality (<20). So, by setting TRAILING to 20 I were able to remove the bases with poor read quality in the end of the reads. 

