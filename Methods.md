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

## Evaluation of assembly
Controlling the quality of the assembly is necessary to ensure reliable results in all steps following the assembly. A first measure of quality assessment is performed in the assembly with Canu, but additional quality measures were computed using QUAST (version 5.0.2). Code for calling the QUAST pipeline:

    quast.py $INPUT \
    -o $OUTPUT \
    -r $REFERENCE \
    -t 4 \
    --gene-finding

The full script can be found [here](https://github.com/matildasofia/GenomeAnalysis/blob/main/Code/01_genome_assembly/02_quast_sbatch.sh). `$INPUT`, `$OUTPUT` and `$REFERENCE` are variables for their respective paths. Four threads are used and gene-finding is set as this is a de novo assembly without an annotated genome as reference. 

## Gene annotation




