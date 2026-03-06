### made a Rose_Genome_assembly directory in scratch and made three directory Analysis,Raw_data and Results inside it.
### Inside Raw_data made two directories Hi-C_data and Pacbio_Hifi_Data 
### Copied the Hi-C and Pac bio data from instructor in both the directories
### In the Analysis directory made two directories 01_Hifiasm and 02_Hifiasm 
### In 01_Hifiasm soft linked the pacbio data from the Raw_data directory
```ln -s path_to_raw_Data/ .```
### make a nano file  hifiasm.sh 

#!/bin/bash

#SBATCH --job-name=Rose_hifiasm

#SBATCH --partition=batch

#SBATCH --mail-type=END,FAIL

#SBATCH --mail-user=sb22201@uga.edu

#SBATCH --ntasks=1

#SBATCH --mem=64gb

#SBATCH --time=08:00:00

#SBATCH --output=Rose_hifiasm.%j.out

#SBATCH --error=Rose_hifiasm.%j.err

#module load hifiasm

ml hifiasm/0.25.0

#
hifiasm -o Hifiasm_output --hg-size 50m subset_SRR29286022.fastq

### Run it in the terminal
[It will generate lots a files and use the   Hifiasm_output.bp.p_ctg.gfa file and convert it to fasta file]
```awk '/^S/{print ">"$2;print $3}' Hifiasm_output.bp.p_ctg.gfa > Hifiasm_output.bp.p_ctg.fasta``` 
### Access the assembly static 
### create nano file name BBMap.sh 

#SBATCH --job-name=BBMap

#SBATCH --partition=batch

#SBATCH --mail-type=END,FAIL

#SBATCH --mail-user=sb22201@uga.edu

#SBATCH --ntasks=1

#SBATCH --mem=64gb

#SBATCH --time=08:00:00

#SBATCH --output=BBMap.%j.out

#SBATCH --error=BBMap.%j.err


ml BBMap/39.19-GCC-13.3.0

stats.sh Hifiasm_output.bp.p_ctg.fasta > Hifiasm_output.bp.p_ctg.stats.txt

### it will generate the .txt file 






