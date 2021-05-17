**Project part status**
- Genome assembly 01: DONE
- Assembly evaluation of the genome: DONE Left: process result
- Structural and functional annotation: DONE Left: process result 
- RNA seq preprocessing (trimmomaatic and fastqc) DONE, result ok!
- Synteny comparison: DONE Left: process result 
-  RNA-seq alignment agains the assembled genome: DONE: Left: process result  
- Differential expression analysis: Not started
  - Htqseq: DONE: Left: process result 
  - dtseq: Script working. Left: Finish up filtering and plots. 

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
- Ran fast qc check on trimmomatic data output script: _07_preprocessing_check_quality.sh_. Copied result to local computer. Quality is good. 


 **22-04-2021**
- Result from RNa check quality BH missses result from the file ending with 72. Went back into the script _ 02_quality_control_RNA_BH.sh _ amd found some extra spaces which might be the source of the error. Removed the spaces and added /BH to get the result in the correct analyse folder. Removed the old result from analyse folder (exist locally on computer if needed again). Ran it again. Ok, all files there. Copied them to local computer. Had a look at them. Quality is good. 

- Result from RNA check quality serum misses resuslt from files ending with 70. 71 pass 1. Went back into script 02_quality_control_RNA_serum.sh. Found extra spaces and an flag of -c for both 70 and 71 seqs. Removed spaces and - c flag. Removed the old outputs (still exist locally if needed acess) from ananlyse folder. Ran it again. Ok, all files there. Copied them to local computer. Looked at them. Quality is good.  

- (Note: Since the quality of them is good already no need for trimming all of them. The trimmed one is also good) 

- **Next time:** start next step according to project plan. Solve github log in issue and upload the new codes to github. 

**24-04-2021**
- Wrote script for RNA alignmend aganist assembled genome. TWo script one for BH one for serum. One script called 08_prequel, had to be run first to get index to be able to run BWA. 
- Note: Choose aln and sampe since we had illumina seq of lenght around 100bp. Amd it said in instruction BWA backtrack is for illumina, uses command aln/same/samse. And sampe is for paired reads.  

**28-04-2021**
- Changed the bwa script (08) to pipe the output to bam files with samtools sort since the memory ran out when used sam files instead. Now it worked. 

- Wrote script for htseq part of Differental expression analysis, script are numbered 09. Note: Uses flag -r pos in htseq command becasue  samtools is by default sortered after coordinates. Used samtools index before htseq otherwise got error that index was missing.

- **Next time:** check output of htseq, write script for dtseq.  

**1 & 2-04-2021**
- Realised missed serum seq 71 in 08_RNA_serum script. So intead of doning everything over again I wrote two addidtional scripts 08_2 and 09_2 that does bwa and htseq on seq71. Ran the scprits and got the correct outputs. 

- Note: In bwa script uses the flad -i ID to include the gene IDs, so get both predicted and actual genes. If used used names wouldn't have gotten the prediced genes. 

**03-05-2021**
- Wrote script for dseq part of differental expression analyse and ran it. 
- **Next time:** Think about what cut of pvalues and fold change to have, try some diffrent ones. Interpret result and compare with article. Make plots to be able to show in the presentation. 

**11-05-2021**
- Added an MAplot to the 10_deseq script. 
- started writing the discussion for the annalyses. 
- **Next time:** Finish the discussion points in the report and start with the presentation. 

**17-05-2021**
- Downloaded new ref genome to use the same as they did in the article. Prevoius have used ref genome from diffrent stand. https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/750/885/GCF_001750885.1_ASM175088v1/GCF_001750885.1_ASM175088v1_cds_from_genomic.fna.gz
- Redid the quast script. Named in X and put result in X. 
- Wrote more on the report. 
