# Genome assembly
## Genome assembly
Genomic DNA of Leptospirillum ferriphilum was sequenced using PacBio single molecule real-time (SMRT), a long-read sequencing method. The software Canu (version 2.2) was used to assemble the raw sequences obtained, which also performs trimming of the reads and quality control as in addition to assemble the sequences. The following commands were used to call the Canu pipeline: 

    canu \
    -p lferriphilum \
    -d $OUTPUT \
    genomeSize=2.41m \
    useGrid=false \
    maxThreads=4 \
    -raw \
    -pacbio $INPUT

The full script can be found [here](https://github.com/matildasofia/GenomeAnalysis/blob/main/Code/01_genome_assembly/01_canu_sbatch.sh). `$INPUT` and `$OUTPUT` are references to the paths of raw reads and to which directory the output files of the software are to be put. `-p` denotes the prefix that is supposed to be used for the output files, `useGrid=false` ensures Canu is running on a local machine and `raw` is used to inform of the characteristics of the input reads.

Two contigs were found in the assembly. 
One of length 2 561 801 and one of length 52 617 bp. 
|#tigID | tigLen | coverage   |     tigClass    |    sugRept |sugBubb |sugCirc |numChildren|
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
|1    |   2 561 801| 21.32 |  contig | no   |   no   |   yes  |   3498|
|2    |   52 617  | 11.16 |  contig | no   |   no   |   no   |   21  |

Christel et al. also found 2 contigs, one of size 2 569 357 with coverage of 574 and one of 41 141 with coverage of 33. The sizes of both contigs are quite similar, at least the larger ones which both correspond to the circular genome of L. ferriphilum. The reason for the study obtaining a lot more coverage on both contigs is unclear. According to PacBio the desired coverage is 10-15, hence the coverage obtained for contig 1 is sufficient. Additional reads were detected by Canu but with coverage of 1 they were not assembled by the software. 

The size of the genome of L. ferriphilum is 2 569 357 bp according to Christel et al., hence the largest contig corresponds to the circular genome of the bacteria. The coverage of this contig is above the desired coverage of 10-15 presented by PacBio. Additional reads were detected by Canu, but with coverage of 1 they were not assembled by the software. 


## Evaluation of assembly
Controlling the quality of the assembly is necessary to ensure reliable results in all steps following the assembly. A first measure of quality assessment is performed in the assembly with Canu, but additional quality measures were computed using QUAST (version 5.0.2). Code for calling the QUAST pipeline:

    quast.py $INPUT \
    -o $OUTPUT \
    -r $REFERENCE \
    -t 4 \
    --gene-finding

The full script can be found [here](https://github.com/matildasofia/GenomeAnalysis/blob/main/Code/01_genome_assembly/02_quast_sbatch.sh). `$INPUT`, `$OUTPUT` and `$REFERENCE` are variables for their respective paths. Four threads are used and gene-finding is set as this is a de novo assembly without an annotated genome as reference. Statistics produced from the quality assessment by QUAST can be seen in the following table:

|****Genome statistics**** | ****lferriphilum.contigs****|
|-- | --|
|Genome fraction (%) | 97.566|
|Duplication ratio | 1.006|
|Largest alignment | 2051677|
|Total aligned length | 2561801|
|NGA50 | 2051677|
|LGA50 | 1|
|****Misassemblies**** |  
|# misassemblies | 1|
|Misassembled contigs length | 2561801|
|****Mismatches**** |  
|# mismatches per 100 kbp | 0|
|# indels per 100 kbp | 12.92|
|# N's per 100 kbp | 0|
|****Statistics without reference**** |  
|# contigs | 2|
|Largest contig | 2561801|
|Total length | 2614418|
|Total length (>= 1000 bp) | 2614418|
|Total length (>= 10000 bp) | 2614418|
|Total length (>= 50000 bp) | 2614418|

Overall, the resulting alignment covers most of the reference genome and the quantity of reads in the contig is even, based on genome fraction and duplication ratio. The small deviation from one could be due to overlaps between contigs in the assembly. QUAST detected one misassembly of the same length as the total aligned length, which suggests that my assembly has some location shift as compared to the reference from Christel et al. This is likely because the genome of the bacteria is circular, and both alignments having origin of replication in different locations. 

To visualize the quality of the contigs created in the assembly, a plot using mummer was created comparing the contigs to the reference from Christel et al. The commands for using the mummer software was as follows: 

    mummer \
    $REFERENCE \
    $INPUT \
    > $OUTPUT/mummer_match.mums
    
    cd $OUTPUT
    
    mummerplot \
    -R $REFERENCE \
    -Q $INPUT \
    -p lferriphilum_mummerplot \
    --png \
    $OUTPUT/mummer_match.mums
    
    gnuplot lferriphilum_mummerplot.gp

The full script can be found [here](https://github.com/matildasofia/GenomeAnalysis/blob/main/Code/01_genome_assembly/03_mummerplot_sbatch.sh)  , and the resulting plot is seen below. 

![lferriphilum_mummerplot](https://github.com/matildasofia/GenomeAnalysis/blob/main/Analysis/01_genome_assembly/03_mummerplot/lferriphilum_mummerplot.png)

The continuous line represents the full conservation between the reference sequence and the assembled contig, the break in the straight line is due to the genome of the bacteria being circular with origin of replication in different locations. Hence there is little to no difference between the compared sequences according to this plot. 


## Gene annotation
A structural and functional annotation of the genome assembly is necessary to map the genome of L.ferriphilum and obtain knowledge of its genes and other structural elements. This is essential for the differential expression analysis to observe which genes are involved in the adaptation of the bacteria in a stressful environment. Prokka is a software pipeline for annotation of prokaryotic, archae and viral genomes which utilizes several different databases for the identification of structural and functional domains, and the version 1.14.6 was used to annotate the genome of L.ferriphilum from the sequence alignment. The following code was used to call the Prokka pipeline:

    prokka \
    --outdir $OUTPUT --prefix lferriphilum --addgenes --force \
    --genus Leptospirillum --species ferriphilum --strain DSM_14647 \
    --gram neg --usegenus \
    $INPUT

||Project | Christel et al.|
|-- | --| --|
|contigs| 2:2 561 801/52 617| 2:2 569 357/41 141|
|CDS| 2600| 1846|
|genes| 2655| 2541 |
|rRNA/tRNA/tmRNA| 6/48/1 | 6/48/1 |
|CRISPR| 1| 1|

_Table ... Summary of annotation results for the project as well as the study performed by Christel et al._

This table shows the annotation as a result from prokka for this project as well as the resulting annotation performed by Christel et al. on Leptospirillum ferriphilum from strain DSM_14647. Many similarities can be seen in the comparison between the results, for example the exact same number of sequences coding for structural RNA. The annotation made in this project could however find both more genes and coding sequences, most likely as a result of the databases used having been updated continuously for the six years since the article was published. 

Questions for annotation: 
 What types of features are detected by the software? Which ones are more reliable
a priori?
- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?
- Why is it more difficult to do the functional annotation in eukaryotic genomes?
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
- How can you evaluate the quality of the obtained functional annotation?
- How comparable are the results obtained from two different structural annotation
softwares?

## Synteny comparison
This sequence was used for the comparison: https://www.ncbi.nlm.nih.gov/nuccore/NZ_CP007243.1 
![act](https://user-images.githubusercontent.com/92314138/235626494-28b22b7c-ac32-480c-afa5-16a82a29a04b.png)


# Differential expression analysis


## Trimming
Was in this project as well as by Christel et al. performed with trimmomatic. The commands used to call the trimmomatic pipeline:

    trimmomatic \
    PE -threads 4 \
    -basein $INPUT \
    -baseout $OUTPUT \
    ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 \
    LEADING:3 \
    TRAILING:3 \
    SLIDINGWINDOW:4:15 \
    MINLEN:36 \

The full script can be found [here](https://github.com/matildasofia/GenomeAnalysis/blob/main/Code/03_differential_expression/02_trimmomatic_sbatch.sh). Suggested parameters and order of processing steps was used as stated in the trimmomatic version manual for paired end trimming. For example, making sure adapter clipping is early on in the process is important to avoid problems down the line and getting satisfactory result so `ILLUMINACLIP` was performed first. Another trimming step is `LEADING`, which trims the start of the reads if the quality is below a certain threshold (in this case 3). Similar to LEADING, `TRAILING` cuts the end of the reads. `SLIDINGWINDOW` is a trimming step which looks at the average quality of a read starting from the 5' end, cutting if the average quality is below a threshold. `MINLEN` is used to scan the read's length disregarding those that are below a specified length. `PE` is set as the sequences was retrieved through paired end sequencing. 

Questions for reads preprocessing has been weaved into the text. As the data obtained contained trimmed reads, trimming through trimmomatic was only performed on one of the raw read pairs to get an understanding of the process. 


## Evaluation of trimming quality
The quality of the reads were recorded both before and after trimming with FastQC (version 0.11.9) for comparison, and MultiQC was used to obtain a summarized report of the quality measurements. The summarized results for raw reads can be found here: [multiqc_report.html](https://github.com/matildasofia/GenomeAnalysis/blob/main/Analysis/03_differential_expression/01_pre_fastQC/multiqc_report.html) , the results for trimmed reads can be found here: [multiqc_report_Psonly_nodouble.html](https://github.com/matildasofia/GenomeAnalysis/blob/main/Analysis/03_differential_expression/03_post_fastQC/multiqc_report_Psonly_nodouble.html)

|Sample Name | M seq raw | M seq trimmed | 
| -- | -- | -- |
|ERR2036629_1 | 24.3 | 21.8 |
|ERR2036629_2 | 24.3 | 21.8 |
|ERR2036630_1 | 25.2 | 22.0 |
|ERR2036630_2 | 25.2 | 22.0 |
|ERR2036631_1 | 20.6 | 15.8 |
|ERR2036631_2 | 20.6 | 15.8 |
|ERR2036632_1 | 27.1 | 16.2 |
|ERR2036632_2 | 27.1 | 16.2 |
|ERR2036633_1 | 24.9 | 22.3 |
|ERR2036633_1 | 24.9 | 22.3 |

_Table ... read counts (million) for raw and trimmed sequencings_

As seen in the table above, the trimming process removed about 19.7% of reads based on the read count for every read file. Even after removing low quality reads a high quantity of reads are left for further analysis, hence the amount of reads should be sufficient to perform the differential expression analysis. However, this could influence the downstream analysis if the error profiles for the sequencing method is biased, in which the removal of reads could result in disrupting the quantity ratios of the RNA reads. Even with this risk, low quality reads might not be of good enough quality to map to the reference, or even map to the wrong location, so removing this should not highly affect the result negatively.  

|||
| -- | -- |
|![fastqc_per_base_sequence_quality_plot (8)](https://github.com/matildasofia/GenomeAnalysis/assets/92314138/3d5a93f9-9275-49fb-9a99-5b8bb289d669)|![fastqc_per_base_sequence_quality_plot (9)](https://github.com/matildasofia/GenomeAnalysis/assets/92314138/b729bdc0-bcec-4621-ab3f-e84e3e9d8cbf)| 

_Figure ... Mean quality score before and after trimming, plot exported from MultiQC report_

Mean quality score both before and after trimming can be seen in the figures. Before trimming, no read had a phred score below 20 representing an accuracy of 99%. One can especially see that the ends of the reads are of poorer quality. After trimming the poor quality ends were removed, and the reads reached a phred score of 30 or above (meaning an accuracy of 99.9 or above). 

![fastqc_sequence_length_distribution_plot (1)](https://github.com/matildasofia/GenomeAnalysis/assets/92314138/00fe2905-8d28-4b87-92cd-e0820a0841f4)
_Figure ... read lengths after trimming, plot exported from MultiQC report_

Before trimming all reads were of length 126 bp, as seen in the plot the reads are of differing length after trimming. Most are of length 120 bp or longer, but some reads have been trimmed to shorter lengths. 

Questions for FASTQC:  
FASTQ files contain the sequence reads as well as their quality scores for each base based on the phred system. Paired reads are in separate files, in our case they have the same prefix but are numbered to separate them. Some issues observed in the data is the lower quality at the ends of the sequences. The paired end reading can solve this in downstream analyses as the lower quality reads obtained in the end of sequences will have a higher quality in the corresponding pair. 


## Mapping
Mapping the RNA transcripts to the genome is necessary to analyze gene expression, to relate each transcript to the reference genome to subsequently analyze the quantity of expressed genes. The trimmed transcripts were mapped to the reference with BWA-MEM since this is the newest and most high performing of the versions for sequences longer than 100 bp (allows 70bp to 1Mbp). Since the trimmed sequences can range between 36-126, this option will produce the best results. The following code was used to call the bwa pipeline:  

    bwa index $REFERENCE -p indexed_reference

    # map each pair of reads
    for F in *P1.trim.fastq.gz
    do
    FILE=$F
    f=$(basename "$FILE" P1.trim.fastq.gz)
    bwa mem \
    -t 4 \
    indexed_reference \
    ${f}P1.trim.fastq.gz ${f}P2.trim.fastq.gz \
    > $OUTPUT
    done

The full script can be found [here](https://github.com/matildasofia/GenomeAnalysis/blob/main/Code/03_differential_expression/05_bwa_mapping_sbatch.sh). The contig file produced by Canu was used as the `REFERENCE` and was indexed as a first step in the mapping process. Further both trimmed paired end files of RNA reads were used as well as the indexed reference to map the reads to the assembled genome. 



- What percentage of your reads map back to your contigs? Why do you think that is?
- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects? 
- What percentage of reads map to genes? 
- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping? 
- What do you interpret from your read coverage differences across the genome? 
- Do you see big differences between replicates?
 
