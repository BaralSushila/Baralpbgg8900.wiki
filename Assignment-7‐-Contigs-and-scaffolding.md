# Juicebox with Hap1 and Hap2 
## make a directory name Hap1 and Hap2 inside 03_juicer directory
## Inside each one make 3 directories fastq, references, restriction_sites
## in the fastq copy the Hi-C subset files that are inside the ```/scratch/sb22201/Rose_Genome_assembly/Raw_data/Hi-C_data```
## in the references directory put the hap1 or hap 2 .fasta file. it is in .gfa format so we need to convert it to .fasta with the commabd awk
awk '$1 == "S" {print ">" $2 "\n" $3}' input.gfa > output.fasta
The .gfa files are in   ```/scratch/sb22201/Rose_Genome_assembly/Analysis/01_Hifiasm``` 
Convert the files in 01_Hifiasm and copy it to references directory
run the command 
```ml BWA/0.7.18-GCCcore-13.3.0```
```bwa index Hifiasm_output.bp.hap1.p_ctg.fasta```
#cd to restriction_sites

```ml Python/3.12.3-GCCcore-13.3.0```

```python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.bp.hap1.p_ctg ../references/Hifiasm_output.bp.hap1.p_ctg.fasta```

```awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.hap1.p_ctg_DpnII.txt > Hifiasm_output.bp.hap1.p_ctg_DpnII.chrom.sizes``` 

```cd ..```
#make a batch job name juicer.sh 

#!/bin/bash

#SBATCH --job-name=juicer

#SBATCH --partition=batch

#SBATCH --mail-type=END,FAIL

#SBATCH --mail-user=sb22201@uga.edu

#SBATCH --ntasks=1

#SBATCH --mem=64gb

#SBATCH --time=08:00:00

#SBATCH --output=juicer.%j.out

#SBATCH --error=juicer.%j.err


#module load juicer

```ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9```

```juicer.sh \
        -g Hifiasm_output.bp.hap1.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output.bp.hap1.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.hap1.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.hap1.p_ctg_DpnII.txt```



## run it in terminal sbatch juicer.sh
## IT WILL GENERATE ALIGNED AND SPLITS DIRECTORY
## Output is in the /aligned folder with named aligned/inter.hic and aligned/merged_nodups.txt
## This file will be uploaded in the Juicebox for further analysis. [Juicebox](https://aidenlab.org/juicebox/)





