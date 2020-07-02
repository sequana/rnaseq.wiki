1. Genome
Check in the folder /pasteur/projets/specific/Biomics/resources/genomes/ if the reference genome has already been indexed

2. Run sequana RNAseq pipeline
if genome has not been indexed then add the "--do-indexing " option to the command line to do it

3. Once pipeline has ended successfully

**Check multiqc_repot.html to see if there is any problem**
***


* General statistics : percentage of aligned reads according to sample name
* FeatureCounts : Assigned vs Unassigned
* Alignment scores : According to mapper provided data Mapped vs Unmapped
* Bowtie 1 : rRNA mapped data should be low less than 3 % ???
* Cutadapt : Trimmed sequence length should be less than 30pb
* FastQC : Reads quality
* Sequence Quality Histograms : Curve has to be flat
* Per Sequence GC Content : Gives an insight of the GC composition for a given experiment. Usually around 50% of GC
* Per Base N Content: Gives an insight of the undetermined bases for a given experiment. Hopefully around 0% of N

**Check RNAdiff report**


***

4. Produce .rst file
