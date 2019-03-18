Welcome to the sprite wiki!

## Requirements: 
1. Python3
2. Samtools
3. Bedtools
4. BWA

## Pipeline:
1. To run the pipeline, BWA index files for the specific reference genome have to be pre-generated.
2. Sample command:

./spriteExo read1 read2 bwa_index 

3. The main output of the above command is the cluster file. 
It will also generate barcoded fastq, sam file, different files after different filtering according to sprite paper. 