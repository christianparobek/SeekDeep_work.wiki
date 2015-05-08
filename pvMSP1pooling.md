Deen did _pvmsp1_ PCRs followed by quantification, pooling, library preps, and more pooling. Eric ended up jumping in to help in the last two steps. Got data back, and we're not getting the indices out that we think we put in:

| Supposed Input | Observed Output |
|:-:|:-:|
| Index 1 (Pool 1) | Index 1  |
| Index 2 (Pool 2) | Index 2 |
| Index 3 (Pool 3) | NA |
| Index 5 (Pool 5) | Index 5 |
| Index 6 (Pool 6) | Index 6 |
| Index 10 (Pool 4) | NA |
| Index 11 (Pool 7) | Index 11 |
| NA | Index 8 |

So we're missing 2 indices that were supposed to be in there, but there's one extra that wasn't supposed to be in there. Also odd are the file sizes: All are 40-80Mb except for 11, which is 150Mb.

Deen's hypothesis for what happened is this: There was an issue with barcodes running out as he was doing the prep, so he thinks that Index 3 ended up as Index 8, and Index 4 + Index 7 got pooled into Index 11.

We're going to extract and look at the extraction stats to see if we can glean any insight from there:

    sequenceTools extractor -fastq /data/bailey/juliano_lab/sequence_reads/microbiome_seq_backups/2015_05_01_PvMSP1_and_OPWs/IonXpress_0 -id ../pvmsp1_multiplex_for22.id -multiplex -checkComplement -minLen 100 -maxLen 400 -qualWindow 50,5,20