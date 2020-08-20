Report any troubleshooting in this page

## salmon indexing

When indexing a reference with salmon, one first needs to generate a transcript fasta file. By default, this step (performed with **gffread**) may lead to warnings and errors when calling **salmon index**. The warnings and errors may be related to transcripts being shorter than the kmer length, or duplicated entries. Using the ``-J`` option in **gffread** should solve the problem; this option removes the transcript that have no start or no stop.


