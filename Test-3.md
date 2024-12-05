Option 2. I want to learn about structural variants and/or vcf files.

Redo the SV calling from the dogwood labs but use Sniffles this time, instead of CuteSV.  

Document all steps in your github. Keep a sensible folder structure. Do your work in /lustre/isaac/proj/UTK0318/test3/analysis

Compare the number of detected SVs between CuteSV (the lab) and Sniffles, and specifically, the number of 

Deletion (DEL)
Duplication (DUP)
Insertion (INS)
Inversion (INV)
Translocation (TRA)
Unknown (UNK)

ssh youruserid@login.isaac.tennessee.edu
cd /lustre/isaac/proj/UTK0318

# Step 1 : Quality control with Fastqc

> Create directory for Fastqc

`mkdir 1_fastqc`
`cd 1_fastqc`

> Create an environment and simultaneously install the software package into it, then activate it.

`mamba create -n fastqc bioconda::fastqc`
`mamba activate fastqc`

> Symbolically link directory to the fastqc.gz files

`ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/CherBrave_Run* .`

> Put the list of filenames into a file

`ls *fastq.gz > files.txt`

> Create sbatch script to run fastqc

`nano run_fastqc.qsh`

`#!/bin/bash`
`#SBATCH -J fastqc`
`#SBATCH --nodes=1`
`#SBATCH --cpus-per-task=3`
`#SBATCH -A ISAAC-UTK0318`
`#SBATCH -p condo-epp622`
`#SBATCH -q condo`
`#SBATCH -t 00:30:00`
`#SBATCH --array=1-3`

`eval "$(conda shell.bash hook)"`
`conda activate fastqc`
`infile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" files.txt)`
`fastqc -t 3 $infile`

> Run Script

`sbatch run_fastqc.qsh`

# Step 2 : Map reads with Minimap2

> Create directory and link to reference genome and read files

`cd /lustre/isaac/proj/UTK0318/dogwood_genome/analysis/sjone218`
`mkdir 2_minimap2`
`cd 2_minimap2`
`ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/CherBrave_Run1_m64310e_211208_183918.fastq.gz`
`ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11* .`

> Install Minimap2

`conda create -n minimap2 bioconda::minimap2`
`conda activate minimap2`

> Create sbatch script to run read mapping

`#!/bin/bash`
`#SBATCH -J minimap2`
`#SBATCH --nodes=1`
`#SBATCH --cpus-per-task=48`
`#SBATCH -A ISAAC-UTK0318`
`#SBATCH -p short`
`#SBATCH -q short`
`#SBATCH -t 03:00:00`
`#SBATCH --mail-type=END`
`#SBATCH --mail-user=sjone218@vols.utk.edu`

`eval "$(conda shell.bash hook)"`
`conda activate minimap2`

> Convert sam to sorted bam using an sbatch script

`#!/bin/bash`
`#SBATCH -J samtools`
`#SBATCH --nodes=1`
`#SBATCH --cpus-per-task=7`
`#SBATCH -A ISAAC-UTK0318`
`#SBATCH -p short`
`#SBATCH -q short`
`#SBATCH -t 00:30:00`
`#SBATCH --mem=28G`
`#SBATCH --mail-type=END`
`#SBATCH --mail-user=mstaton1@utk.edu`

`module load samtools`
`samtools sort -m 4G -@ 6 -o CherBrave_Run1.bam CherBrave_Run1.sam`
`samtools flagstat CherBrave_Run1.bam > CherBrave_Run1.stats`
`samtools index -@ 6 CherBrave_Run1.bam`

> Install and run Qualimap with sbatch script to gain more informative statistics

`conda create -n qualimap bioconda::qualimap`
`conda activate qualimap`

`#!/bin/bash`
`#SBATCH -J qualimap`
`#SBATCH --nodes=1`
`#SBATCH --cpus-per-task=3`
`#SBATCH -A ISAAC-UTK0318`
`#SBATCH -p condo-epp622`
`#SBATCH -q condo`
`#SBATCH -t 00:30:00`
`#SBATCH --mem=12G`

`eval "$(conda shell.bash hook)"`
`conda activate qualimap`
`qualimap bamqc -bam CherBrave_Run1.bam -outdir bamstats -nt 3 --java-mem-size=10G`

# Step 3 : Call SVs using sniffles 

> create a directory and symbolically link data

`mkdir 3_sniffles`
`cd 3_sniffles`
`ln -s ../2_minimap2/CherBrave_Run1.bam`
`ln -s ../2_minimap2/CherBrave_Run1.bam.bai`
`ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11.fasta`

> Create environment and install package

`conda create -n sniffles bioconda::sniffles`
`conda activate sniffles`

> Run Sniffles
`sniffles -i CherBrave_Run1.bam -v CherBrave_Run1output.vcf`

> Analysis

`conda install -c bioconda bcftools`

Number of SVs

`bcftools view -H CherBrave_Run1output.vcf | wc -l`

Number of deletions, insertions, duplications, inversion, translocations, and unknown SVs

`bcftools view -i 'INFO/SVTYPE="DEL" || INFO/SVTYPE="INS" || INFO/SVTYPE="TRA" || INFO/SVTYPE="UNK" || INFO/SVTYPE="INV" || INFO/SVTYPE="DUP"' CherBrave_Run1output.vcf | wc -l`

# Step 4 : view SV statistics using Survivor 
`conda activate survivor`
`SURVIVOR stats CherBrave_Run1output.vcf -1 -1 -1 CherBrave_Run1.gt.vcf.stats`
`cat CherBrave_Run1.gt.vcf.stats`


scp sjone218@dtn1.isaac.utk.edu:/lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11.fasta\* .
scp sjone218@dtn1.isaac.utk.edu:/lustre/isaac/proj/UTK0318/dogwood_genome/intermediate_files/CherBrave_Run1.Chr11.140M.bam\* .