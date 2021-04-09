## Aim of the project


## Analyse
**Genome assembly with PacBio reads.**

Software: Canu (5h, 1 core) 

For this step no need for trimming. 

**Assembly evaluation.**

Softwere: Quast (15min, 1 core)  

**Structural and functional annotation.**

Softwere for annotation: Prokka (5min 1core)

**Synteny comparison with a closely related genome.**

Softwere: Blastn

**Reads preprocessing: trimming + quality check (beforeand after)**

Softwere for reads and quality control: FastQC (time?) 

Softwere for preprocessing: Trimmomatic (50min per file, 1 core)

Used for illumina sequences to to trim and crop data as well as remove adapters. 

**RNA-Seq reads alignment against the assembled genome.**

Aligner softwere: BWA (paired end reads 30min 1 core) (single reads 15min 1 core) 

Mapping RNA agains assembled genome

**Differential expression analysis between rich medium and heat-inactivated serum conditions.**

Softwere: Htseq (paired-end reads ~ 2-7 h, 1 core) (single reads < 10 min, 1 core)

## Time planning

## Data management organization

_Structure of folder genomeanalysis_project_

- analyses
  - 01_genome_assembly
  - 02_quality_check_RNA
- codes % Folder containing codes and scripts
  - README.md
  - small_commands.txt
- raw_data % Folder containing soft links to the raw data
  - genomics_data
    - Illumina
    - Nanopore
    - Pacbio
  - transcriptomics_data 
    - RNA-Seq_BH  
    - RNA-Seq_Serum  
    - Tn-Seq_BHI  
    - Tn-Seq_HSerum  
    - Tn-Seq_Serum
- README.md


