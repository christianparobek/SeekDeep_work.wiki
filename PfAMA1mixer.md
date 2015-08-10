These samples were initially PCR'ed with MIDs, then pooled and prepped using several different IT indices, then those were pooled and prepped using a single Illumina index. We have in hand the FASTQ from Illumina, so we'll have to split this FASTQ twice - once by IT index and once by MID.

Also, these samples were sequenced 2x300. We could merge these the R1 and R2 reads using PEAR, but we'll initially try it just using R1, and then using R2. It's like we have a sequencing control. We can do this because the PCR products are <300 bps.

The reads provided take the form:

    N[ION TORRENT ADAPTERS SEQUENCE][IT BARCODE][AMA1 SEQUENCES]
    N[CATCTCATCCCTGCGTGTCTCCGACTCAG][NNNNNNNNNN][AMA1 SEQUENCES]

I got the IT barcodes/indices from the company. So, need to trim the first 31 bases (N + adapter) and put this in `~/SeekDeep/Jess/2015_08_05_PfAMA1/data/`:

    sequenceTools trimReads -forwardBases 30 -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_07_AGTCAA_L001_R1_001.fastq

Next, split the output file on barcodes + primers:

    SeekDeep extractor -fastq ~/SeekDeep/Jess/2015_08_05_PfAMA1/data/trimmed_MSAMA_07_AGTCAA_L001_R1_001.fastq -id ~/SeekDeep/extractor_ids/IT_indices.id -multiplex -checkComplement -noForwardPrimer -noReverse

This extracted reads in all expected IT indices, but because of sequencing errors it also threw out a few reads of other indices - deleted those by hand. Now, extract each of these files into the MIDs. However, there are rando sequencing tags and such external to the MIDs, so I need to have `extractor` skip those sequences and extract straight at the barcode.