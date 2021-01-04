
The summary.html entry point leads you to a MultiQC report. This report contains many images that are sometimes difficult to interpret.

## Presence of ribosomal RNA

[comment]: <> (B4487)


![](https://github.com/sequana/rnaseq/blob/master/doc/images/rRNA.png?raw=true)

## DGE on several GFF features

You will need to build your own GFF file using sequana.gff3 module

    from sequana.gff3 import GFF3
    g = GFF3(YOURFILE)
    g.save_gff_filtered(features=['gene', 'mRNA'])


