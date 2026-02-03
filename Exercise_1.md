### See your location
    Pwd
### From home go to scratch directory
  cd /scratch/sb22201
#### make a new directory in scratch directory
   mkdir Exercise_1
### go to EXercise_1
   cd Exercise_1
### See the content in EXercise_1
     ls 
### Open another terminal 
### see your location
    pwd
### go to desktop
    cd Desktop 
### See content in Desktop 
    ls
### change your directory to PBGG\ 8900/
     cd PBGG\ 8900/
      ls 
### Transfer the files you have Fasta_1.txt.txt and Fasta_2.txt.txt to teaching cluster
          scp ./Fasta_1.txt.txt sb22201@txfer.gacrc.uga.edu:/scratch/sb22201/Exercise_1/
          scp ./Fasta_2.txt.txt sb22201@txfer.gacrc.uga.edu:/scratch/sb22201/Exercise_1/
### Go to 1st terminal
#### open nano 
    grep "seq" Fasta_1.txt.txt | wc -l
    grep "species" Fasta_2.txt.txt | wc -l
### Save nano file as script.sh
### Run the script.sh 
      bash script.sh
(it will show the word count in Fasta_1.txt.txt and Fasta_2.txt.txt) 

