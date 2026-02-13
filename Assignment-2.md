# Go to the Commandline_Lab directory
```cd/scratch/sb22201/Commandline_Lab```

# make a directiory name zebrafish in there
```mkdir zebrafish```
# make two directory for the homework zebrafishblast and zebrafishdiamond

```mkdir zebrafishblast```
```mkdir zebrafishdiamond```

# 1. go to zebrafishblast
```cd zebrafishblast```

# make a nano file in it named zebrafish_blast.sh

```nano zebrafish_blast.sh```

# Inside the nano file 
#!/bin/bash

### loading blast

module load  BLAST+/2.16.0-gompi-2024a

### zebrafish protein download copied github page 

curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download

### gunzip zebrafish protein

gunzip zebrafish.1.protein.faa.gz

### Make zebrafish protein blast database

makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebrafishprotein_database

### copy the mgProteome.fasta file

cp /work/pbgg8900/instructor_data/mgProteome.fasta .

### Run BLAST

blastp -query mgProteome.fasta -db zebrafishprotein_database -out zebrafishblast_result.txt -outfmt 6

# Exite the nanofile 
# Run the zebrafish_blast.sh in your terminal
```bash zebrafish_blast.sh```

# This will generate the blast result with zebrafishblast_result.txt and this is our result

# 2. Go to the zebrafishdiamond directory
``` cd ..```
``` cd zebrafishdiamond```
# make a nano file with zebrafish_diamond.sh 

```nano zebrafish_diamond.sh```
# Inside the nano file 
#!/bin/bash
### load diamond
module load  DIAMOND/2.1.15-GCC-13.3.0

### copy files from zebrafishblast beacuse i already have a gunzip file made during my blast work 
cp ../zebrafishblast/zebrafish.1.protein.faa .

###  making diamond database
diamond makedb --in zebrafish.1.protein.faa -d zebrafish_diamonddb

###  copy mgProteome.fasta . from github homework
cp /work/pbgg8900/instructor_data/mgProteome.fasta .

###  run diamond
diamond blastp -q mgProteome.fasta -d zebrafish_diamonddb -o zebrafishdiamond_result.txt -f 6

# Exit the nano 
# Run the zebrafish_diamond.sh in you terminal
```bash zebrafish_diamond.sh```

# This will generate a zebrafishdiamond_result.txt file and it is our result.

# RESULT DISCUSSION
In this assignment, we did the analysis for same query file against zebrafish protein database using BLAST and DIAMOND. BLAST gave 11,611 total matches using code ```wc -l``` while DIAMOND gave 699 total alignments. In addition, the number of unique queries was determined using code ```cut -f1 result file.txt | sort -u | wc -l```. The total unique query protein was found to be 450 for BLAST and 121 for DIAMOND. The huge difference in BLAST and DIAMOND results could be due to the high sensitivity of BLAST program compared to DIAMOND. Although DIAMOND was not as sensitive as BLAST, but its speed was much faster that BLAST. 





 
