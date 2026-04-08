## while doing Sra to fastq 
#!/bin/bash
#SBATCH --job-name=SRA_FASTQ
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=SRA_FASTQ.%j.out
#SBATCH --error=SRA_FASTQ.%j.err

#load SRA tool kit

module load SRA-Toolkit/3.2.0-gompi-2024a

#CONVERT SRA TO FASTQC

fasterq-dump --split-3 --skip-technical SRR7774157.sra

## Fastq to fastqc
#!/bin/bash
#SBATCH --job-name=raw_fastqc
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=raw_fastqc.%j.out
#SBATCH --error=raw_fastqc.%j.err

#load FastQC module

module load FastQC/0.12.1-Java-11

#Run FastQC on read 1

fastqc SRR7774157_1.fastq

#Run FastQC on read 2

fastqc SRR7774157_2.fastq

## Cutadapt fastq files 
#!/bin/bash
#SBATCH --job-name=cutadapt
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=cutadapt.%j.out
#SBATCH --error=cutadapt.%j.err

 module load cutadapt/4.9-GCCcore-13.3.0

 cutadapt \
 -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
 -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT \
 -q 10,10 \
 -m 30 \
 --pair-filter=any \
 -o trimmed_R1.fastq \
 -p trimmed_R2.fastq \
 SRR7774157_1.fastq SRR7774157_2.fastq

## fastqc on trimmed file 
#!/bin/bash
#SBATCH --job-name=fastqc_trimmed
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=fastqc_trimmed.%j.out
#SBATCH --error=fastqc_trimmed.%j.err

#load FastQC module

module load FastQC/0.12.1-Java-11

#Run FastQC on read 1

fastqc trimmed_R1.fastq

#Run FastQC on read 2

fastqc trimmed_R2.fastq



