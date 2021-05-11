## Aim of the project
The aim of this project is to re-analyse the data of article 1 and re-evaluate their conclusions. 

In the article _RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resisant Enterococcus faecium durig growth in human serum_. The bacteria _E. faecium_ is a commensial, found in the gut, and are often the cause of bloodstream infection in hozpitalized patients. A big problem is it has developed resistance to multiple antibiotics. How the bacteria grow by which mechanism has previosly not been studied. The goal of the article is to find and identify which genes contribute to the growth of _E. faecium_ in human blood.

## Hypotesis and goals for the project 
- My hypothesis is that I will get similar result to the ones in the article, probably not the exact same numbers but in the same area of numbers. 
- My goal for this project is to gain a better understanding on how this types of ananlyse piplelines are done and gain further knowledge about the topics we have gone over in the lectures. 

## Analyse
**Genome assembly with PacBio reads.**

Software: Canu (5h, 1 core)

Canu is designed for long read- sequencing technologies. (questions to answere page 29.). For this step no need for trimming. 


**Assembly evaluation.**

Softwere: Quast (15min, 1 core)  

Quast will evaluate how good the newly assembled genome are. (questions to answere page 30.) 


**Structural and functional annotation.**

Softwere for annotation: Prokka (5min 1core)

The softwere combines both structural and functional annnotation. It predicts and identify genetic ellements encoded in the genome. (questions on p 34.) 


**Synteny comparison with a closely related genome.**

Softwere: Blastn (1core 15min)


**Reads preprocessing: trimming + quality check (beforeand after)**

Softwere for reads and quality control: FastQC (time?) 

FastQC checks the quality contol of short reads. Generates a report where it can be seen if there is a problem with the data. Done for transcriptomics RNA data for BH and Serum of paired reads. [insert report from FATSQC reads down below]

- FastQC for RNA-Seq_BH 
- FastQC for RNA-Seq-Serum 
 
Softwere for preprocessing: Trimmomatic (50min per file, 1 core)

Trimmomatic used to crop, trim  and remove adapters from data. For this we've already given trimmed data but will need to do it for one specific sample. (Used for illumina sequences to to trim and crop data as well as remove adapters.) 


**RNA-Seq reads alignment against the assembled genome.**

Aligner softwere: BWA (paired end reads 30min 1 core) (single reads 15min 1 core) 

Mapping RNA agains assembled genome. (Questions on page 36) 


**Differential expression analysis between rich medium and heat-inactivated serum conditions.**

Softwere: Htseq (paired-end reads ~ 2-7 h, 1 core) (single reads < 10 min, 1 core)


## Checkpoints

In order for the project to finish on time the following chechpoints are to be met. Each date is followed by a list of what should be met before the date in question.

**15/4**
- Genome assembly 
- Assembly evaluation of the genome 
- Structural and functional annotation 
- Some RNA seq preprocessing 

**28/4**
- Synteny comparison 
- All RNA pre-processing 
- Started with the RNA-seq alignment agains the assembled genome 

**4/5**
- All done with RNA-seq alignment agains the assembled genome
- Done with Differential expression analysis
- Done with all types of analyses


## Data management organization

_Structure of folder genomeanalysis_project_

- analyses
  - 01_genome_assembly
  - 02_quality_check_RNA
  - 03_assembly_evaluation
  - 04_struc_func_anno
  - 05_synteny
  - 06_preprocessing_RNA
  - 07_preprocessing_check_quality
  - 08_RNA_alg_assem_geno
    - BH_bwa_aln
    - BH_bwa_sampe
    - serum_bwa_aln
    - serum_bwa_sampe
  - 09_htseq
  - 10_deseq

- codes % Folder containing codes and scripts
  - README.md
  - small_commands.txt
  -additional sh of sbatch job for the analyses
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
  - ref_genome 
  - related_genome
- README.md


