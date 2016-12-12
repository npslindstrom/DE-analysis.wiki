So over the weekend I resubmitted the sbatch script for unzipping the reference genome and it seems to have worked out. Thus the next step was to use the reference genome to make an indexed reference genome. I used the GTF-files of new genome annotations from Gencode: http://www.gencodegenes.org/releases/current.html

Hopefully it works. 

The sbatch script was written like this: 

`#!/bin/bash`

`# OPTIONS:`

`#SBATCH -A g2016025`
`#SBATCH -t 2:00:00`
`#SBATCH -o ../logs/star.aln.out`                 
`#SBATCH -e ../logs/star.aln.err`                 
`#SBATCH -p node -n 8`                            
`#SBATCH --mail-type=All`              
`#SBATCH --mail-user=npslindstrom@gmail.com`


`# Add the modules needed for the program(s) your're about to run:`
`module load bioinfo-tools`
`module load star/2.5.0a`
`# module load FASTQC/0.11.5`


`# cd to the directory where the data is (of course, use your own user name):`
`cd /home/nilsl/lncRNA_proj`


`# generating genome indices, I have taken the options straight from the STAR manual.`

`star`
 `--runThreadN 8`
 `--runMode genomeGenerate`
 `--genomeDir ../genomedir`
 `--genomeFastaFiles ../Homo_sapiens.GRCh38.dna.primary_assembly.fa`
 `--sjdbGTFfile ../annotationGTF/gencode.v25.annotation.gtf`
 `--sjdbOverhang 100`
