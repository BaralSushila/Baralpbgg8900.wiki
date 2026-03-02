## Create a nano file with name fastqc_SRR7774156_2.sh
```nano fastqc_SRR7774156_2.sh```
##  Inside nano file 
 
#!/bin/bash

#SBATCH --job-name=FastQC_2

#SBATCH --partition=batch

#SBATCH --mail-type=END,FAIL

#SBATCH --mail-user=sb22201@uga.edu

#SBATCH --ntasks=1

#SBATCH --mem=8gb

#SBATCH --time=01:00:00

#SBATCH --output=FastQC_2.%j.out

#SBATCH --error=FastQC_2.%j.err

#load FastQC module

module load FastQC/0.12.1-Java-11

#Run FastQC on read 2

fastqc SRR7774156_2.fastq

## Run the nano script in your terminal 
```sbatch fastqc_SRR7774156_2.sh```

## To check if the job is done or not 
```SRR7774156$ squeue -u sb22201```
if it says R its running and if it says ST work is complete.

## To check content  
```ls```
 
## If it shows SRR7774156_2_fastqc.html  SRR7774156_2_fastqc.zip  work is done.

## To transfer the .html file to local computer
## Open another terminal 
```Cd Desktop```
 
```Cd PBGG8900```

```Scp sb22201@txfer.gacrc.uga.edu:/scratch/sb22201/Commandline_Lab/SRR7774156/SRR7774156_2_fastqc.html .```