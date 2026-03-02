#!/bin/bash

#SBATCH --job-name=cherokee_rose

#SBATCH --partition=batch

#SBATCH --mail-type=END,FAIL

#SBATCH --mail-user=sb22201@uga.edu

#SBATCH --ntasks=1

#SBATCH --mem=64gb

#SBATCH --time=08:00:00

#SBATCH --output=cherokee_rose.%j.out

#SBATCH --error=cherokee_rose.%j.err

#copy instructor data

```cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data/*.fastq .```

#moldule load jellyfish

```ml Jellyfish/2.3.1-GCC-13.3.0```

#Run jellyfish

```jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf```

#Create histogram

```jellyfish histo reads.jf > reads.histo```
