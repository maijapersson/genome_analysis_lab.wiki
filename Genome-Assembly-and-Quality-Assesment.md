## Method
The assembly was created using the program canu which was accessed through Uppmax. To run the program the bioinfo-tools module was loaded as well as the program, canu version 2.0. Then the assembly started by using the following command:

`canu -p assembly -d analyses/01_genome_assembly/ genomeSize=3m -pacbio data/raw_data/DNA_raw_data/ERR2028*`

Since the estimated running time was 12 hours the command was submitted as a batch job where 2 cores where requested.

## Result

## Discussion