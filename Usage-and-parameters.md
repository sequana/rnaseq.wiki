Let us consider this command line:

    sequana_rnaseq --input-directory ../data --aligner bowtie2 --genome-directory  leptospira --rnadiff-mode one_factor 

An analysis could be as simple as that. You need to tell the pipeline where to find the fastq.gz file using --input-directory option. 
Then, you should decide upon the aligner to be used (here bowtie2). Since RNAseq aligns reads on a reference and uses annotation for the feature count, you should indicates the path where to find the genome and its annotation. It should be a directory (here leptospira). The pipeline expects to find leptospira.fa and leptospira.gff file (or .gbk). Finally, we set the type of differential analysis that will be performed. This option may be optional in the future but is currently compulsary. This can be changed later on. 

All other options have default values. 

Let us mention some useful options 

* strandness is guessed but you can force the pipeline to use your choice.
* How to count the feature: on exon, gene, etc
* we check whether the reference genome has already been indexed. If not, run the sequana_rnaseq pipeline using "--do-indexing " option.



