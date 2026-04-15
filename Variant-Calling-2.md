```sb22201@teach-sub1 varient_calling$ mkdir 05_GATK
sb22201@teach-sub1 varient_calling$ cd 05_GATK/

sb22201@teach-sub1 05_GATK$ cp /work/pbgg8900/instructor_data/mapped_SRR7774156_sorted.bam .

sb22201@teach-sub1 05_GATK$ ls

mapped_SRR7774156_sorted.bam

sb22201@teach-sub1 05_GATK$ module load SAMtools

sb22201@teach-sub1 05_GATK$ samtools flagstat mapped_SRR7774156_sorted.bam > mapped_SRR7774156_sorted.stats

sb22201@teach-sub1 05_GATK$ ls

mapped_SRR7774156_sorted.bam  **mapped_SRR7774156_sorted.stats**
sb22201@teach-sub1 05_GATK$ head -n1 /SRR7774156-trimmed-pair1.fastq | cut -f 1 -d ' '
head: cannot open '/SRR7774156-trimmed-pair1.fastq' for reading: No such file or directory
sb22201@teach-sub1 05_GATK$ nano picard.sh
#!/bin/bash
#SBATCH --job-name=picard
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=picard.%j.out
#SBATCH --error=picard.%j.err

ml picard/3.3.0-Java-17
java -jar $EBROOTPICARD/picard.jar \
AddOrReplaceReadGroups \
I=mapped_SRR7774156_sorted.bam \
O=Final_SRR7774156_sorted_read_groups.bam \
RGSM=SRR7774156 \
RGLB=SRR7774156 \
RGPL=illumina \
RGPU=@SRR7774156.1

sb22201@teach-sub1 05_GATK$ sbatch picard.sh
Submitted batch job 22156
sb22201@teach-sub1 05_GATK$ ls
Final_SRR7774156_sorted_read_groups.bam  mapped_SRR7774156_sorted.stats  picard.22156.out
mapped_SRR7774156_sorted.bam             picard.22156.err                picard.sh
sb22201@teach-sub1 05_GATK$ samtools index Final_SRR7774156_sorted_read_groups.bam
sb22201@teach-sub1 05_GATK$ ls
Final_SRR7774156_sorted_read_groups.bam      mapped_SRR7774156_sorted.bam    picard.22156.err  picard.sh
Final_SRR7774156_sorted_read_groups.bam.bai  mapped_SRR7774156_sorted.stats  picard.22156.out
sb22201@teach-sub1 05_GATK$ nano duplicates.sh 
#!/bin/bash
#SBATCH --job-name=duplicates
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=32gb
#SBATCH --time=04:00:00
#SBATCH --output=duplicates.%j.out
#SBATCH --error=duplicates.%j.err

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17
ml SAMtools/1.21-GCC-13.3.0

gatk MarkDuplicatesSpark \
 -I Final_SRR7774156_sorted_read_groups.bam \
 -M Final_SRR7774156_metrics_dup.txt \
 -O Final_SRR7774156_sorted_dup_reads.bam

samtools index Final_SRR7774156_sorted_dup_reads.bam
sb22201@teach-sub1 05_GATK$  ls
Final_SRR7774156_metrics_dup.txt           Final_SRR7774156_sorted_read_groups.bam      duplicates.22175.out            picard.22156.err
Final_SRR7774156_sorted_dup_reads.bam      Final_SRR7774156_sorted_read_groups.bam.bai  duplicates.sh                   picard.22156.out
Final_SRR7774156_sorted_dup_reads.bam.bai  alignment.sh                                 mapped_SRR7774156_sorted.bam    picard.sh
Final_SRR7774156_sorted_dup_reads.bam.sbi  duplicates.22175.err                         mapped_SRR7774156_sorted.stats

sb22201@teach-sub1 05_GATK$ nano alignment.sh
#!/bin/bash
#SBATCH --job-name=alignment
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=alignment.%j.out
#SBATCH --error=alignment.%j.err

module load picard/3.3.0-Java-17

java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics \
 R= /scratch/sb22201/varient_calling/SRR7774157/Tcacao_523_v2.Chrom.0.fa \
 INPUT=Final_SRR7774156_sorted_dup_reads.bam \
 OUTPUT=Final_SRR7774156_Alignment_metrics.txt

sb22201@teach-sub1 05_GATK$ sbatch alignment.sh```


