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

sb22201@teach-sub1 05_GATK$ sbatch alignment.sh

Step-13 
nano variant_call.sh
#!/bin/bash
#SBATCH --job-name=variant_call
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=32gb
#SBATCH --time=04:00:00
#SBATCH --output=variant_call.%j.out
#SBATCH --error=variant_call.%j.err

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17
ml SAMtools/1.21-GCC-13.3.0

# Prepare Reference for GATK
gatk CreateSequenceDictionary -R Tcacao_523_v2.Chrom.0.fa
samtools faidx Tcacao_523_v2.Chrom.0.fa

# Call variant for base callibaration
gatk HaplotypeCaller \
 -R Tcacao_523_v2.Chrom.0.fa \
 -I Final_SRR7774156_sorted_dup_reads.bam \
 -O Final_SRR7774156_Variant_raw.vcf


Step 14
nano extract_variants.sh
#!/bin/bash
#SBATCH --job-name=extract_variants
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=16gb
#SBATCH --time=02:00:00
#SBATCH --output=extract_variants.%j.out
#SBATCH --error=extract_variants.%j.err

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk SelectVariants \
 -R Tcacao_523_v2.Chrom.0.fa \
 -V Final_SRR7774156_variant_raw.vcf \
 -select-type SNP \
 -O Final_SRR7774156_SNP_raw.vcf

gatk SelectVariants \
 -R Tcacao_523_v2.Chrom.0.fa \
 -V Final_SRR7774156_variant_raw.vcf \
 -select-type INDEL \
 -O Final_SRR7774156_INDEL_raw.vcf

Expected output is Final_SRR7774156_Variant_raw.vcf

Step 14  nano SNPs_Indels
 #!/bin/bash
#SBATCH --job-name=SNPs_Indels
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=16gb
#SBATCH --time=02:00:00
#SBATCH --output=SNPs_Indels.%j.out
#SBATCH --error=SNPs_Indels.%j.err

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk SelectVariants \
 -R Tcacao_523_v2.Chrom.0.fa \
 -V Final_SRR7774156_Variant_raw.vcf \
 -select-type SNP \
 -O Final_SRR7774156_SNP_raw.vcf

gatk SelectVariants \
 -R Tcacao_523_v2.Chrom.0.fa \
 -V Final_SRR7774156_Variant_raw.vcf \
 -select-type INDEL \
 -O Final_SRR7774156_INDEL_raw.vcf
Final_SRR7774156_SNP_raw.vcf and Final_SRR7774156_INDEL_raw.vcf generated.

step 15 Filter SNPs and INdels
nano filterSNPs_Indels
#!/bin/bash
#SBATCH --job-name=filterSNPs_Indels
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=16gb
#SBATCH --time=02:00:00
#SBATCH --output=filterSNPs_Indels.%j.out
#SBATCH --error=filterSNPs_Indels.%j.err

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Filter SNPs
gatk VariantFiltration \
 -R Tcacao_523_v2.Chrom.0.fa \
 -V Final_SRR7774156_SNP_raw.vcf \
 -O Final_SRR7774156_SNP_filtered.vcf \
 --filter-name "QD_filter" --filter-expression "QD < 2.0" \
 --filter-name "FS_filter" --filter-expression "FS > 60.0" \
 --filter-name "MQ_filter" --filter-expression "MQ < 40.0" \
 --filter-name "SOR_filter" --filter-expression "SOR > 4.0"

# Filter INDELs
gatk VariantFiltration \
 -R Tcacao_523_v2.Chrom.0.fa \
 -V Final_SRR7774156_INDEL_raw.vcf \
 -O Final_SRR7774156_INDEL_filtered.vcf \
 --filter-name "QD_filter" --filter-expression "QD < 2.0" \
 --filter-name "FS_filter" --filter-expression "FS > 200.0" \
 --filter-name "SOR_filter" --filter-expression "SOR > 10.0"

step 16 Remove filter variants
nano RemoveFilterVariant.shn
#!/bin/bash
#SBATCH --job-name=remove_filtered
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=8gb
#SBATCH --time=01:00:00
#SBATCH --output=remove_filtered.%j.out
#SBATCH --error=remove_filtered.%j.err

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Keep only PASS SNPs
gatk SelectVariants \
 --exclude-filtered \
 -V Final_SRR7774156_SNP_filtered.vcf \
 -O Final_SRR7774156_BR_SNP_filtered.vcf

# Keep only PASS INDELs
gatk SelectVariants \
 --exclude-filtered \
 -V Final_SRR7774156_INDEL_filtered.vcf \
 -O Final_SRR7774156_BR_INDEL_filtered.vcf

Step 17 Base recalibration 
nano recalibration.sh
#!/bin/bash
#SBATCH --job-name=recalibration
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=16gb
#SBATCH --time=02:00:00
#SBATCH --output=recalibration.%j.out
#SBATCH --error=recalibration.%j.err

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk BaseRecalibrator \
 -R Tcacao_523_v2.Chrom.0.fa \
 -I Final_SRR7774156_sorted_dup_reads.bam \
 --known-sites Final_SRR7774156_BR_SNP_filtered.vcf \
 --known-sites Final_SRR7774156_BR_INDEL_filtered.vcf \
 -O Final_SRR7774156_Recalibration_data.table

# Step 18 apply base recalibration
nano apply_baserecalibration.sh
#!/bin/bash
#SBATCH --job-name=recalibration
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=16gb
#SBATCH --time=02:00:00
#SBATCH --output=recalibration.%j.out
#SBATCH --error=recalibration.%j.err

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk BaseRecalibrator \
 -R Tcacao_523_v2.Chrom.0.fa \
 -I Final_SRR7774156_sorted_dup_reads.bam \
 --known-sites Final_SRR7774156_BR_SNP_filtered.vcf \
 --known-sites Final_SRR7774156_BR_INDEL_filtered.vcf \
 -O Final_SRR7774156_recalibration_data.table

# Step 19 
Variant calling 
nano variant_calling.sh
 #!/bin/bash
#SBATCH --job-name=BRvariant_calling
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=BRvariant_calling.%j.out
#SBATCH --error=BRvariant_calling.%j.err

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk HaplotypeCaller \
 -R Tcacao_523_v2.Chrom.0.fa \
 -I Final_SRR7774156_BR_reads.bam \
 -O Final_SRR7774156_BR_Variant_raw.g.vcf \
 -ERC GVCF



```


