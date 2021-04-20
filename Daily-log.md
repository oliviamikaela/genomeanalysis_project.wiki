**06-04-2021**
- Started project plan 
- Set up folders in uppmax and softlinked raw data files 

**09-04-2021**
- Filled in softwerer and times in project plan 
- Ran genome assembly in canu 
- Created scripts for quality check of RNA for fastqc 
- **Next time**: run fastqc scripts 

**12-04-2021**
- Finished project plan

**14-04-2021**
- Assembly evaluation with Quast. _Script:_ 03_03_assembly_evaluation.sh 
- Structural and functional annotation with Prokka of genome assembly _file_: genome_assembly.contigs.fasta _script:_ 04_struc_func_anno.sh
- Downloaded reference genome from NCBI command in small_commands.txt

 https://www.ncbi.nlm.nih.gov/assembly/GCF_010120755.1 
 
- Found related specie for synteny (Enterococcus faecalis) from https://www-ncbi-nlm-nih-gov.ezproxy.its.uu.se/Taxonomy/Browser/wwwtax.cgi?mode=Undef&id=1350&lvl=3&keep=1&srchmode=1&unlock 

    specie Enterococcus faecalis https://www.ncbi.nlm.nih.gov/assembly/GCF_000393015.1 

- Downloaded related genome (Enterococcus faecalis) from NCBI command in small_commands.txt
- Ran synteny for related specie compared to assembled genome _script:_ 05_syneny.sh
- RNA preprocessing with Fastqc for serum and BH RNA sequences. _script:_02_quality_control_RNA_serum.sh  02_quality_control_RNA_BH.sh  
- **Next time:** Check preprocesssing result, add to Project plan from Linneas comments. 

**20-04-2020**
- Ran trimmomatic on one sequnece from BH raw_data trim_paired_ERR1797972_pass_1 and trim_paired_ERR1797972_pass_2 with script: _06_preprocessing_RNA.sh_
- Ran fast qc check on trimmomatic data output script: _07_preprocessing_check_quality.sh_ 


 