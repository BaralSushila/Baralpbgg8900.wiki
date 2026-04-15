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
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=duplicates.%j.out
#SBATCH --error=duplicates.%j.err
module load GATK
module load SAMtools

gatk MarkDuplicatesSpark \
        -I Final_SRR7774156_sorted_read_groups.bam \
        -M Final_SRR7774156_metrics_dup.txt \
        -O Final_SRR7774156_sorted_dup_reads.bam

# Index your bam file
samtools index Final_SRR7774156_sorted_dup_reads.bam```


