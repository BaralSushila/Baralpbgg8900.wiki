#make a directory 3D_DNa and
## link the fasta and juicer output
ln -s Path_to/Juicer/aligned/merged_nodups.txt .
ln -s Path_to/Juicer/references/*fasta .
## make a script name 3D_DNA.sh
 #!/bin/bash
#SBATCH --job-name=3D_DNA
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=3D_DNA.%j.out
#SBATCH --error=3D_DNA.%j.err

ml 3D-DNA/201008-foss-2023a-Python-2.7.18


run-asm-pipeline.sh Hifiasm_output.bp.p_ctg.fasta merged_nodups.txt

## Save the new assembly (FASTA Format) after the Juicebox correction and run 3D-DNA again for updated assemblies

## make a new directory Busco and move the fasta file to the directory 
## Run Busco
#!/bin/bash
#SBATCH --job-name=BUSCO
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=BUSCO.%j.out
#SBATCH --error=BUSCO.%j.err

ml BUSCO/5.8.3-foss-2023a

busco -i Hifiasm_output.bp.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results

## make a new directory Siry
copy the fasta file to current directory
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Syri/*.fa .

## make a .txt file name genome.txt 
hap1_subset_9.fa        Hap1_Chr09      lw:1.5
hap2_subset_9.fa        Hap2_Chr09      lw:1.5

## make a genome.sh 
#!/bin/bash
#SBATCH --job-name=syri
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sb22201@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=syri.%j.out
#SBATCH --error=syri.%j.err
ml purge
ml minimap2/2.29-GCCcore-13.3.0
ml SAMtools/1.21-GCC-13.3.0
minimap2 --eqx -ax asm5 hap1_subset_9.fa hap2_subset_9.fa > hap1-vs-hap2.sam
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
rm hap1-vs-hap2.sam
ml purge
ml SyRI/1.7.1-foss-2023a
syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
ml purge
ml plotsr/1.1.0
plotsr --sr syri.out --genomes genome.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300
 [It will generate .png file]




<img width="2834" height="2156" alt="ChBrave_chr9-vs-K2_chr9" src="https://github.com/user-attachments/assets/b0d0811c-d220-457d-83e1-3a78244c1451" />




