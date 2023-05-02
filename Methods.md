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
#tigID  tigLen  coverage        tigClass        sugRept sugBubb sugCirc numChildren
1       2561801 21.32   contig  no      no      yes     3498
2       52617   11.16   contig  no      no      no      21

len
   Length of the sequence, in bp.
reads
   Number of reads used to form the contig.
class
   Type of sequence.  Unassembled sequences are primarily low-coverage sequences spanned by a single read.
suggestRepeat
   If yes, sequence was detected as a repeat based on graph topology or read overlaps to other sequences.
suggestBubble
   If yes, sequence is likely a bubble based on potential placement within longer sequences.
suggestCircular
   If yes, sequence is likely circular.  The fasta line will have a trim=X-Y to indicate the non-redundant coordinates

## Evaluation of assembly
Controlling the quality of the assembly is necessary to ensure reliable results in all steps following the assembly. A first measure of quality assessment is performed in the assembly with Canu, but additional quality measures were computed using QUAST (version 5.0.2). Code for calling the QUAST pipeline:

    quast.py $INPUT \
    -o $OUTPUT \
    -r $REFERENCE \
    -t 4 \
    --gene-finding

The full script can be found [here](https://github.com/matildasofia/GenomeAnalysis/blob/main/Code/01_genome_assembly/02_quast_sbatch.sh). `$INPUT`, `$OUTPUT` and `$REFERENCE` are variables for their respective paths. Four threads are used and gene-finding is set as this is a de novo assembly without an annotated genome as reference. 

To visualize the quality of the contigs created in the assembly, a plot using mummer was created. The commands for using the mummer software was as follows: 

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

The full script can be found [here](https://github.com/matildasofia/GenomeAnalysis/blob/main/Code/01_genome_assembly/03_mummerplot_sbatch.sh).
![lferriphilum_mummerplot](https://user-images.githubusercontent.com/92314138/235629785-31cbb82e-1668-4927-82cd-be21545b5e56.png)


## Gene annotation
A structural and functional annotation of the genome assembly is necessary to map the genome of L.ferriphilum and obtain knowledge of its genes and other structural elements. This is essential for the differential expression analysis to observe which genes are involved in the adaptation of the bacteria in a stressful environment. Prokka is a software pipeline for annotation of prokaryotic, archae and viral genomes which utilizes several different databases for the identification of structural and functional domains, and the version 1.14.6 was used to annotate the genome of L.ferriphilum. The following code was used to call the Prokka pipeline:

    prokka \
    --outdir $OUTPUT --prefix lferriphilum --addgenes --force \
    --genus Leptospirillum --species ferriphilum --strain DSM_14647 \
    --gram neg --usegenus \
    $INPUT

Results:
organism: Leptospirillum ferriphilum DSM_14647 
contigs: 2
bases: 2614418
CDS: 2600
CRISPR: 1
gene: 2655
rRNA: 6
tRNA: 48
tmRNA: 1

## Synteny comparison
This sequence was used for the comparison: https://www.ncbi.nlm.nih.gov/nuccore/NZ_CP007243.1 
![act](https://user-images.githubusercontent.com/92314138/235626494-28b22b7c-ac32-480c-afa5-16a82a29a04b.png)

# Differential expression analysis


## Trimming

    trimmomatic \
    PE -threads 4 \
    -basein $INPUT \
    -baseout $OUTPUT \
    ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 \
    LEADING:3 \
    TRAILING:3 \
    SLIDINGWINDOW:4:15 \
    MINLEN:36 \

The full script can be found [here](https://github.com/matildasofia/GenomeAnalysis/blob/main/Code/03_differential_expression/02_trimmomatic_sbatch.sh). Suggested parameters and order of processing steps was used as stated in the version manual for paired end trimming. Making sure adapter clipping is early on in the process is crucial for a satisfactory result. 

## Evaluation of trimming quality
The quality of the reads were recorded both before and after trimming with FastQC (version 0.11.9) for comparison. 

## Mapping
Performed with BWA-MEM since this is the newest and most high performing of the versions for sequences longer than 100 bp (allows 70bp to 1Mbp). Since the sequences range between 36-126 (in one file, check the others). 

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

The full script can be found [here](https://github.com/matildasofia/GenomeAnalysis/blob/main/Code/03_differential_expression/05_bwa_mapping_sbatch.sh). 