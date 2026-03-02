# Login to Commandline_Lab in scratch directory
# Make a directory name SRA_rosefiles in it 
#make a .txt file with the SRX numbers you want to download from ncbi
# Inside the nano file write 
SRX24805347
SRX24803190
SRX24803145
# Make a download_script.sh script to submit the job for the SRA files download 
#inside the download_script.sh
#!/bin/bash

#SBATCH --job-name=SRA_download

#SBATCH --partition=batch

#SBATCH --mail-type=END,FAIL

#SBATCH --mail-user=sb22201@uga.edu

#SBATCH --ntasks=1

#SBATCH --mem=64gb

#SBATCH --time=08:00:00

#SBATCH --output=SRA_download.%j.out

#SBATCH --error=SRA_download.%j.err

#load SRA tool kit

module load SRA-Toolkit/3.2.0-gompi-2024a

#prefect the .txt file that we created (we used the --max-size u because the file was too large)

prefetch --max-size u --option-file  class_rose_data.txt
# Run the download_script.sh in terminal 
```sbatch download_script.sh```
#This will download the three SRA files 
# For each SRA files we need to convert it to fastq 
# submit a batch job for each SRA files creating a .sh files
#!/bin/bash

#SBATCH --job-name=SRA_FASTQC

#SBATCH --partition=batch

#SBATCH --mail-type=END,FAIL

#SBATCH --mail-user=sb22201@uga.edu

#SBATCH --ntasks=1

#SBATCH --mem=64gb

#SBATCH --time=08:00:00

#SBATCH --output=SRA_FASTQC.%j.out

#SBATCH --error=SRA_FASTQC.%j.err

#load SRA tool kit

module load SRA-Toolkit/3.2.0-gompi-2024a

#CONVERT SRA TO FASTQC

fasterq-dump --split-files SRR29286022.sra
# Run the .sh file
``` sra_fastqc.sh``` 
# This will generate a SRR29286022.fastq 
# Do quality control for the .fastq by doing fastqc submitting a batch job 
 #!/bin/bash

#SBATCH --job-name=FastQC

#SBATCH --partition=batch

#SBATCH --mail-type=END,FAIL

#SBATCH --mail-user=sb22201@uga.edu

#SBATCH --ntasks=1

#SBATCH --mem=64gb

#SBATCH --time=08:00:00

#SBATCH --output=FastQC.%j.out

#SBATCH --error=FastQC.%j.err

#load FastQC module

module load FastQC/0.12.1-Java-11

#Run FastQC on read 2

fastqc SRR29286022.fastq


# Run this .sh file in terminal
# It will generate .html and .zip file 
# We specific Sra has single end so we did not do multi qc but for other two files we did multi qc by 
```module load MIltiQC```

```multiqc .```

# This will generate multiqc_report.html and multiqc_data
# Export the .html to your local computer

