

Before starting you need to decide on ...



1. For the RNAseq pipeline analysis
* The URL of the reference genome needed to do the mapping
* annotation. discuss about gtf/gff
* aligner: bowtie2, salmon, kallisto, star
* remove duplicate (optional)
* strandness is guessed but can be provided either to check the correctness of the guess, or force the pipeline to use your choice.
* How to count the feature: on exon, gene, etc
* we check whether the reference genome has already been indexed. If not, run the sequana_rnaseq pipeline using "--do-indexing " option.


2. For RNAdiff analysis :
* Experience conditions to tune the batch parameter in DeSeq R script
* The target file via a google form for example

3. Go term analysis

* will use sequana.enrichment module

