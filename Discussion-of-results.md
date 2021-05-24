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
To evaluate the result, one could compare annotation of the assembly to an annotation to the reference genome. Another way is to use another annotation software with the same input. If the result is good, then these two should give more or less the same annotation. To get a better annotation one could also work to get the assembly better as well.  Lastly there exist some softweres to evaluate the annotation, an example of this are BUSCO or BEACON. 


## Synteny comparison with a closely related genome.


## Reads preprocessing: trimming + quality check (beforeand after)


## RNA-Seq reads alignment against the assembled genome.


## Differential expression analysis between rich medium and heat-inactivated serum conditions.


# Overall discussion of the end result. 

### References
NCBI taxonomy browser, Link: https://www-ncbi-nlm-nih-gov.ezproxy.its.uu.se/Taxonomy/Browser/wwwtax.cgi?mode=Undef&id=1350&lvl=3&keep=1&srchmode=1&unlock  [14-04-2021]

Zhang X, de Maat V, Guzmán Prieto AM, Prajsnar TK, Bayjanov JR, de Been M, Rogers MRC, Bonten MJM, Mesnage S, Willems RJL, van Schaik W. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC Genomics. 2017 Nov 21;18(1):893. doi: 10.1186/s12864-017-4299-9. PMID: 29162049; PMCID: PMC5699109.