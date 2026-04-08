# Make a directory varient_calling 
### make a nano script to prefetch the data 
#!/bin/bash
#SBATCH --job-name=SRAcocao
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=SRAcocao.%j.out
#SBATCH --error=SRAcocao.%j.err

#load SRA tool kit
module load SRA-Toolkit/3.2.0-gompi-2024a

#prefect the SRR file  
prefetch SRR7774157

[it will download the SRR7774157 inside the directory]
# cd to the SRR7774157 directory
we can see .sra file in there { do all the below steps inside the SRR7774157 directory}

 

##  Convert SRA to Fastq 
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

##  Quality control [Fastq to fastqc]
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

## Fastqc on trimmed file 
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

# Copy the reference genome (inside SRR7774157 directory)

cp /work/pbgg8900/instructor_data/Chocolate_Genome/Tcacao_523_v2.Chrom.0.fa .

## Index reference genome 
#!/bin/bash
#SBATCH --job-name=index_genome
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=index_genome.%j.out
#SBATCH --error=index_genome.%j.err

module load  BWA/0.7.18-GCCcore-13.3.0

bwa index Tcacao_523_v2.Chrom.0.fa

### it will generate 
 Tcacao_523_v2.Chrom.0.fa                       
 Tcacao_523_v2.Chrom.0.fa.amb
 Tcacao_523_v2.Chrom.0.fa.sa                        
 Tcacao_523_v2.Chrom.0.fa.ann      
 Tcacao_523_v2.Chrom.0.fa.bwt       
 Tcacao_523_v2.Chrom.0.fa.pac 

## Read alignment/mapping
#!/bin/bash
#SBATCH --job-name=alignment
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=align.%j.out
#SBATCH --error=align.%j.err

module load  BWA/0.7.18-GCCcore-13.3.0

module load  SAMtools/1.21-GCC-13.3.0

bwa mem Tcacao_523_v2.Chrom.0.fa trimmed_R1.fastq trimmed_R2.fastq | samtools view -bSh - > SRR7774157_sorted.bam

[ this step will match our DNA reads to reference genome and produce a BAM file for downstream analysis like variant calling]

## Find out the percentage map (flagstat.sh)
#!/bin/bash
#SBATCH --job-name=flagstat
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=flagstat.%j.out
#SBATCH --error=flagstat.%j.err

module load SAMtools/1.21-GCC-13.3.0

#calculate mapping stats
samtools flagstat SRR7774157_sorted.bam

[cat cat flagstat.<>.out and we see mapped percentage . for my work it was 54.07% mapped]

## bam to .sam file
#!/bin/bash
#SBATCH --job-name=bam_sam
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=bam_sam.%j.out
#SBATCH --error=bam_sam.%j.err

module load SAMtools/1.21-GCC-13.3.0

#convert bam to sam

samtools view -h SRR7774157_sorted.bam > SRR7774157_sorted.sam












