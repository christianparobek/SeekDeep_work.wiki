This experiment uses the standard setup: MID'ded amplicons are pooled and prepped (using Illumina this time). Upload the data onto BIB6, then extract reads from the 6 Illumina index fastqs (#8-13) into `2015-08-05_PvMSP1`. This was sequenced on 2x300 chemistry, and we could either merge the reads or analyze R1, and then R2 separately. We will take the latter approach since the reads are individually long enough to span the amplicon and since merging may introduce unknown problems. 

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