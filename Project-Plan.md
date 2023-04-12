### Project aims

This project is based on the article "_Multi-omics Reveals the Lifestyle of the Acidophilic, MineralOxidizing Model Species Leptospirillum ferriphilum_" (Christel et al 2017), which aims to assemble and annotate the full genome of _L.ferriphilum_. In addition, a differential expression analysis is performed comparing the gene expression of a continuous bacterial culture and a biomining culture. The continuous culture was steadily provided with ferrous iron as its energy source while the biomining culture was given chalcopyrite, giving the opportunity to evaluate which genes are part of the adaptation of _L.ferriphilum_ to its niche acidic and metal-rich environments. 

### Analyses to be made

* Genome assembly of PacBio reads. This is going to be performed with Canu, which also includes preprocessing of the raw reads. 
* Quality assessment of genome assembly. Performed with Quast in addition to the quality control performed by Canu in the genome assembly. 
* Structural and functional annotation of genome assembly. Performed with Prokka.
* Synteny comparison with a closely related genome with blastn, visualized with ACT. 
* Preprocessing of RNA reads, including trimming and quality check. Quality check is to be performed both before and after trimming. Since Illumina was used to produce the reads, FastQC will be used. The results can in addition be compared to the already trimmed reads available in the data. 
* Differential expression analysis through mapping and counting RNA-seq reads. The mapping part where reads are aligned to a reference genome will be performed with the software package BWA. Based on the resulting mapping, the software HTseq will be used to obtain the quantity of mapped reads and the R library DESeq2 will be used to quantify the measurements. 


### Time plan

The project span over the period 20/3 - 17/5 2023. Time bottlenecks in terms of software usage are the genome assembly with Canu (approximated to 11,5 h), mapping of RNA reads with BWA (estimated to 5 h with two cores), and quantification of mapped RNA reads with HTseq (estimated to 8 h). Since these three softwares take a lot of time, proper preparation and time management is needed.

| Week | 12 | 13 | 14| 15 | 16 | 17 | 18 | 19 | 20|
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| Project activity | Project planning | Project planning, organization and genome assembly| Easter | Genome assembly and annotation | Synteny comparison and preprocessing of RNA reads | Differential expression analysis | Analysis of results | Analysis of results, finishing and presentation preparation | Presentation preparation|

If time allows, further analyses may be performed such as refinement of the results from the assembly and annotation as well as comparative genomics. All software runs should be finished before the first of may. 

### Data organization

Data supplied consists of raw reads of both DNA and RNA from the paper. Data will be stored in a separate folder with restricted version control. Raw data is supplied in a folder independent of my personal one, and will not be posted in the github repository. Folders will be organized as follows:

* Data
  * Metadata
  * Processed data
* Analysis
  * Genome_assembly
  * Annotation
  * Differential expression analysis
* Code
  * Genome_assembly
  * Annotation
  * Differential expression analysis

All additional files and subdirectories will be number assigned as 001_filename.txt to sort files in chronological order. 