We're exploring uncharted territory with this experiment. We want to co-cluster Ion Torrent reads (from blood) from January with the Illumina reads (from mosquitoes fed on that blood) that we just got back. We also want to initially cluster the LDB data so that we can get relative haplotype frequencies within the patient population, then use those popUIDs to cluster in the mosquitoes. The Ion Torrent data is on BIB2 while the Illumina data is on BIB6. Extract reads from both libraries (6 Illumina index fastqs #8-13) into `BIB6:~/SeekDeep/Jess/2015-08-05_PvMSP1`. The Illumina data was sequenced using 2x300 chemistry, so we could either merge the reads or analyze R1, and then R2 separately. What we have been doing (for Jess' PfAMA1 and SteveM's microsatellites) is just analyzing R1. Merging could possibly introduce unknown problems.

####R1 Reads

First, extract:

    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_08* -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_09* -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_10* -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_11* -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_12* -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_13* -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex

The `-qualCheck 25 -qualCheckCutOff 0.75` is what Nick recommends for Illumina. The `-variableStart 250` is necessary because this is a short amplicon (some <100) sequenced to 300 bps.

Next, need to make the additional output directories for the `qluster` step:

    sequenceTools makesampledirectories -file names.tab.txt -dout R1/clustering

Next, `qluster` the reads:

    cd ~/SeekDeep/Jess/2015_08_05_PvMSP1/R1/MSAMA_08*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/8.tab.txt
    cd ../MSAMA_09*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/9.tab.txt
    cd ../MSAMA_10*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/10.tab.txt
    cd ../MSAMA_11*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/11.tab.txt
    cd ../MSAMA_12*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/12.tab.txt
    cd ../MSAMA_13*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/13.tab.txt

Next, process the clusters:

    sequenceTools processClusters -fastq output.fastq -par ~/SeekDeep/param_files/strict_nothingAtAll -population -markChimeras -keepChimeras -condensedCollapse


####R2 Reads

First, extract the reads as above:

    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_08_CAGATC_L001_R2_001.fastq -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_09_CTTGTA_L001_R2_001.fastq -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_10_ACTTGA_L001_R2_001.fastq -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_11_GATCAG_L001_R2_001.fastq -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_12_TAGCTT_L001_R2_001.fastq -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_13_GGCTAC_L001_R2_001.fastq -id ~/SeekDeep/extractor_ids/pvmsp1.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -multiplex

Next, need to make the additional output directories for the `qluster` step:

    sequenceTools makesampledirectories -file names.tab.txt -dout R2/clustering

Next, `qluster` the reads:

    cd ~/SeekDeep/Jess/2015_08_05_PvMSP1/R2/MSAMA_08*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/8.tab.txt
    cd ../MSAMA_09*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/9.tab.txt
    cd ../MSAMA_10*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/10.tab.txt
    cd ../MSAMA_11*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/11.tab.txt
    cd ../MSAMA_12*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/12.tab.txt
    cd ../MSAMA_13*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/13.tab.txt

Next, process the clusters:

    sequenceTools processClusters -fastq output.fastq -par ~/SeekDeep/param_files/strict_nothingAtAll -population -markChimeras -keepChimeras -condensedCollapse