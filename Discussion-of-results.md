# Discussion of methods and their individual results 

## Genome assembly with PacBio reads.
For the genome assembly the software Canu was used since it is designed for long read sequencing technologies and the raw data was sequenced with Pacbio which is  a long-read sequencing technique. In this analyse there are no need for trimming since the raw data is already trimmed to avoid exceed the memory limit in Uppmax.
 
The result from Canu consists of several different files and in further analyses only the fasta file will be used. When looking at the result there are 9 contigs. In the report (Zhang et al. 2017) they had 7 contigs. One plausible explanation of this is that two of the contigs have accidentally been split into two. Of the nine contigs found there are 4 circular which is the same number as they found in the article. 

In the result the longest contig are at 2775628 bp and the shortest 9787bp which is fairly like the length they reported in the article in which they chromosome had a length of length 2,765,010 and the 6 plasmids lengths between 9.3 kbp and 223.7 kbp. 


## Assembly evaluation.
To evaluate the assembly the software Quast was used with the same reference genome as they used in the article, E745 Enterococcus faecium. 

The total length of the assembly is 3153598 bp and the reference genome is 3168410bp. When looking at the N50 length for the assembly it is at 2775628bp. The maximum value of the N50 can only be the length of the chromosome. This means that the assembly has successfully assembled the full chromosome in a scaffold. The most common to evaluate an assembly is to look at the N50 or N90 value. But these values do  not say much by just themselves. If the scaffold are not assembled correct then a larger N50 value will not matter. 

The genome fraction is at 98.377 revealing that the assembled genome is very close to the reference genome. One explanation for the differences is that in the article they assembled their genome with Celera assembler, and this project used Canu. Since different assembler works differently so they will yield at least some differences in the results. 


## Structural and functional annotation.
The structural and function annotation was done with the software Prokka. In the result the following features along with their number where reported: 

![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/annotering_features.PNG)

The number of hypothetical proteins found where 1361. These findings are less reliable than the genes since those have been annotated against a “real” gene. 
To evaluate the result, one could compare annotation of the assembly to an annotation to the reference genome. Another way is to use another annotation software with the same input. If the result is good, then these two should give more or less the same annotation. To get a better annotation one could also work to get the assembly better as well.  Lastly there exist some softweres to evaluate the annotation, an example of this are BUSCO (SIB n. d.)  


## Synteny comparison with a closely related genome.
Blastn was done with the genome assembly against a close relative. The specie relative was chosen by looking at the taxonomy browser for a specie close to Enterococcus faecium, the specie Enterococcus faecalis was chosen (NCBI taxonomy browser). 
Looking at the result from blastn shows several sequence matches ranging between 70 to 100% identity. The e value is 0 which is good since one want to have as low e value as possible. And most of the matches are for contig 1. This is reasonable since we only compare against the other species chromosome . 

Ordinary output from blastn is good if one want see all the matches.  Depending on further analyses different output results would be necessary. 
In the plot made in R below. The thicker lines could be a sign of synteny between the assembly and their close relative. But overall the two species are not a very close match as can see. If one would like to look for synteny in a closer relative an option would be to use the same specie but from another strand instead.  

![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/synteny.png)

## Reads preprocessing: trimming + quality check (before and after)
The RNA sequences are already trimmed beforehand. And by doing quality check on the sequences with FastQC it shows that the sequences have a good quality. The plots for both RNA sequences for BH and Serum can be seen below and they all have the bases in the green area. The figures show the pass 1 sequnces for every RNA sequnce. 

**FastQc graphs for BH RNA sequnces.** 
![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/QC_BH_72.PNG)
![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/QC_BH_73.PNG)
![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/QC_BH_74.PNG)

**FastQc graphs for serum RNA sequnces.** 
![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/QC_serum_69.PNG)
![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/QC_serum_70.PNG)
![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/QC_serum_71.PNG)

To try doing a trim the software Trimmomatic was used on one sequence, one RNA sequnce from the BH set (number 72). The leading and trailing options were changed to 36 instead of 3 to try to see more of a change when running FastQC to measure the quality. This means that if a base had a quality under that value, it would be removed, and the sequence would show up as a shorter sequence. The result show that the quality has not changed so there is no need to trim all sequences before use since they already have good quality (figure below). Which was shown previous already. So, in future analyses the original data for the RNA sequences are used. 

**FastQC result for trimmed sequnce.**
![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/QC_after_trim_forward.PNG)

If a sequence has very poor quality so a lot must be removed from it, it would result in a worse mapping against the assembled genome since the sequences no longer are fully intact and can be matches as thoroughly. In those cases, it might be preferably to redo the RNA sequencing part. 


## RNA-Seq reads alignment against the assembled genome.
To align the RNA sequences against the assembly the software BWA was used.  None of the replicas has any QC  failed read indicating that the read quality is good, as previously checked in RNA quality. 

To get the percentage of reads mapping back to contigs was obtained using samtools flagstat. The result can be seen in the table below. The bacteria living in BH are in the first column and the bacteria living in serum are shown in the second column. There are three rows since there where three files for each group. The total percentage for each group is therefore 92.87% for serum and  93.84% for BH. 

![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/BWA_contig_mapped.PNG)

To investigate the percentage of reads mapping to genes samtools stats was used on all six files from the BWA output and so finding the total number of reads for each replicate. Then looking at the bottom of the result file from Htseq the number of reads not mapped to any read could be found. Dividing this by the total number of reads gives the percentage of reads not mapped to genes. To get the percentage mapped to genes its one minus the percentage not mapped to genes. The percentages for the two groups can be seen in the table below. 

![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/BWA_reads_mapped_genes.PNG)

## Differential expression analysis between rich medium and heat-inactivated serum conditions.
## Htseq 
After running Htseq the distribution of the gene counts can be seen in the figures below, one for BH and one for serum. The different colours in the graphs distinguish between the replicas. The bottom is very clustered since the most of the genes have a count of zero. For the ones that are a bit spread out there is clear to see that each cluster comes in three, one count from each replica. Indicating that the different replicas are very close to each other. The plots vary between each other for example in gene number around 1400.
 
![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/distribution_counts_locus_tag_BH.png)
![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/distribution_per_gene_locus_tag_serum.png)

There is not set value for how many counts a gene must be to indicate that the gene is expressed. 
There must be a significant difference between them and usually one can use a p value to indicate if there exist values to compare with. In genomics however it is more common to use the q value to indicate significance. 

## Deseq
The table below show the result for the top 10 most upregulated genes from the Deseq result which had a cut-off value of p value of 0.05 and Log2Fold change at larger than one. The gene name and Product was collected from the structural and functional annotation result by going by the Locus tag and included in the result table for a better understanding. 

![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/dseq_top10_upregulated.PNG)

In the article they used a q value off 0.001 as cut off value. Here a p value was used instead. A q value accounts for the false discovery rate which a p value does not(Statistics How Two, 2021). When looking at the top upregulated the p value is so low that it should be still is okay to use the pvalue as cut off for this. The Deseq was run a second time this time with a p value <0,001 and a fold change above 1.

In the figure below are the volcano plot showcased. The red points are the genes that are above the cut off values and the black points are below the cut off value. The first plot is with p<0,05 and log2foldChange>1, the second plot are p value<0,001 and log2FoldChange>1. 

![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/deseq_plot_res_p0.05_FC1.png)
![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/plot_res_p0_001_FC1.png)

Similar to the Volcano plot in the MA plot are the significant genes above cut off value shown in blue and below in grey. The first plot is with p<0,05 and log2foldChange>1, the second plot are p value<0,001 and log2FoldChange>1

![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/deseq_plotMA.png)
![](https://github.com/oliviamikaela/genomeanalysis_project/blob/main/Graphs/plotMA_FC1.png)

Normalization is used to be able to more accurate compare raw data from different samples with each other. Deseq2, which is used here,  models the normalization inside a Generalized Linear model and does not just use normalised counts. It uses is to be able to compare the gene counts from different samples(hbc training n. d.).

To further improve the result the statistical power could be increased. To do this  one could use more replicates, filter the significant values more and use the q value instead of p value. 


# Overall discussion of the end result. 
In the article (Zhang et al. 2017)  the result they got was that 27.8% of the genes were differently expressed. 
In the part structural and functional annotation, a total of 3235 genes where found. In the result from Deseq after filtrating the significant genes a total of 1292 genes were found to be differently expressed. This gives a percentage of 39,9%. When instead using the p value off 0,001 as cut off the significant expressed genes are at 1219. This gives a percentage of 37,8 % so it is not that big of a difference. A reason for the difference between the article and this project could have to do with the annotation of genes and the chosen threshold for filtering. In the article they used a cut-off of q <0.001  instead of the p value. 

In the article they found a cluster of genes which has to do with purine synthesis as the most upregulated genes. And as can be seen in the result table from Deseq part 9 of the top ten upregulated genes has to do with purine synthesis. 

In the article the specific mention the genes purL, purH and purD that they found was required for growth in serum upon further analyses of Tn-seq experiments. The same three genes are in the top ten table from the Deseq analysis. 

To conclude the percentage of differently expressed genes were 39,9% or 37,8% in this project compared to the articles 27.8%. In both the article and this project, the most upregulated gene of significance is involved in purine synthesis. 


### References
hbctrainign, n. d., Link: https://hbctraining.github.io/DGE_workshop/lessons/02_DGE_count_normalization.html [23-05-2021]

NCBI taxonomy browser, Link: https://www-ncbi-nlm-nih-gov.ezproxy.its.uu.se/Taxonomy/Browser/wwwtax.cgi?mode=Undef&id=1350&lvl=3&keep=1&srchmode=1&unlock  [14-04-2021]

SIB , n.d., link: https://busco.ezlab.org/busco_userguide.html [19-05-2021]

Statistics How Two, 2021, Link: https://www.statisticshowto.com/q-value/#:~:text=A%20p%2Dvalue%20is%20an,to%20get%20from%20a%20test. [24-05-2021]

Zhang X, de Maat V, Guzmán Prieto AM, Prajsnar TK, Bayjanov JR, de Been M, Rogers MRC, Bonten MJM, Mesnage S, Willems RJL, van Schaik W. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC Genomics. 2017 Nov 21;18(1):893. doi: 10.1186/s12864-017-4299-9. PMID: 29162049; PMCID: PMC5699109.