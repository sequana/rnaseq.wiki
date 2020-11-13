

Before starting you need to get some information and files. 

1. For the RNAseq pipeline analysis
* Get the reference genome needed to do the mapping step. This shoudl be retrieved from e.g. https://www.ncbi.nlm.nih.gov/
* Get the annotation file (either genbank or GFF) from the NCBI website as well.
* decide upon the mapper/aligner: bowtie2, star (kallisto, salmon in the future)
* strandness is guessed but you can force the pipeline to use your choice.
* How to count the feature: on exon, gene, etc
* we check whether the reference genome has already been indexed. If not, run the sequana_rnaseq pipeline using "--do-indexing " option.


2. For RNAdiff analysis :
* Experience conditions to tune the batch parameter in DeSeq R script
* The target file via a google form for example


