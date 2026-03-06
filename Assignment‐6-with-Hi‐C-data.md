### In 02_Hifiasm soft linked the pacbio data and Hi-C data from the Raw_data directory (all 3 files)
```ln -s path_to_raw_Data/ .```
### make a nano file  hifiasm.sh 

#!/bin/bash

#SBATCH --job-name=Hifiasm

#SBATCH --partition=batch

#SBATCH --mail-type=END,FAIL

#SBATCH --mail-user=sb22201@uga.edu

#SBATCH --ntasks=1

#SBATCH --mem=64gb

#SBATCH --time=08:00:00

#SBATCH --output=Hifiasm.%j.out

#SBATCH --error=Hifiasm.%j.err

#module load Hifiasm
ml hifiasm/0.25.0

#Hifiasm with Hi-C data
hifiasm -o Hifiasm_output_Hi-C --hg-size 50m --h1 subset_SRR29288224_1.fastq  --h2 subset_SRR29288224_2.fastq subset_SRR29286022.fastq


### Run it in the terminal
[It will generate lots a files and use the  Hifiasm_output_Hi-C.hic.p_ctg.gfa  file and convert it to fasta file]
```awk '/^S/{print ">"$2;print $3}' Hifiasm_output_Hi-C.hic.p_ctg.gfa  >Hifiasm_output-Hi-C.hic.p_ctg.fasta  ``` 
### Access the assembly static 
### create nano file name  assembly.sh
#!/bin/bash
#SBATCH --job-name=BBMap
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=BBMap.%j.out
#SBATCH --error=BBMap.%j.err

#module load BBMap
ml BBMap/39.19-GCC-13.3.0


stats.sh Hifiasm_output-Hi-C.hic.p_ctg.fasta > Hifiasm_output-Hi-C.hic.p_ctg.stats.txt



### it will generate the .txt file 

