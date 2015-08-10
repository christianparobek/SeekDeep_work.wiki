These samples were initially PCR'ed with MIDs, then pooled and prepped using several different IT indices, then those were pooled and prepped using a single Illumina index. We have in hand the FASTQ from Illumina, so we'll have to split this FASTQ twice - once by IT index and once by MID.

Also, these samples were sequenced 2x300. We could merge these the R1 and R2 reads using PEAR, but we'll initially try it just using R1, and then using R2. It's like we have a sequencing control. We can do this because the PCR products are <300 bps.

