These samples were initially PCR'ed with MIDs, then pooled and prepped using several different IT indices, then those were pooled and prepped using a single Illumina index. We have in hand the FASTQ from Illumina, so we'll have to split this FASTQ twice - once by IT index and once by MID.

Also, these samples were sequenced 2x300. We could merge these the R1 and R2 reads using PEAR, but we'll initially try it just using R1, and then using R2 if needed. It's like we have a sequencing control. We can do this because the PCR products are <300 bps.

The reads provided roughly take the form:

    N[ION TORRENT ADAPTERS SEQUENCE][IT BARCODE][SEQ TAG][MID][FORWARD PRIMER][AMA1 SEQUENCES]...
    N[CATCTCATCCCTGCGTGTCTCCGACTCAG][NNNNNNNNNN][SEQ TAG][MID][FORWARD PRIMER][AMA1 SEQUENCES]...

And that's just for the forward reads. I got the IT barcodes/indices from the company. So, need to trim the first 31 bases (N + adapter) and put this in `~/SeekDeep/Jess/2015_08_05_PfAMA1/data/`:

    sequenceTools trimReads -forwardBases 30 -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_07_AGTCAA_L001_R1_001.fastq

Next, split the output file on barcodes + primers. Because of rando sequencing tags and such things external to the MIDs (all part of the IT adapter setup), we need to use the `-variableStart` flag. Based on when we did this back in April 2015, we had some contamination in some of the MIDs, so use `-compareSeq` to identify those events. Remember, index 7 is Jaymin's from a long time ago - not relevant for our analysis now. Had to up the `-variableStart` parameter from `30` to `40` because it wasn't trimming enough off the end at `30`.

    sequenceTools extractor -fastq NAIonXpress_1.fastq -id ~/SeekDeep/extractor_ids/pfama1.id -multiplex -checkComplement -variableStart 40 -contamination -compareSeq TTTGGTAAAGGTATAATTATTGAGAATTCAAATACTACTTTTTTAACACCGGTAGCTACGGGAAATCAAGATTTAAAAGATGGAGGTTTTGCTTTTCCTCCAACAGAACCTCTTATGTCACCAATGACATTAAATGTTATGAGAGATTTTTATAAAAATAATGAATATGTAAAAAATTTAGATGAATTGACTTTA
    sequenceTools extractor -fastq NAIonXpress_2.fastq -id ~/SeekDeep/extractor_ids/pfama1.id -multiplex -checkComplement -variableStart 40 -contamination -compareSeq TTTGGTAAAGGTATAATTATTGAGAATTCAAATACTACTTTTTTAACACCGGTAGCTACGGGAAATCAAGATTTAAAAGATGGAGGTTTTGCTTTTCCTCCAACAGAACCTCTTATGTCACCAATGACATTAAATGTTATGAGAGATTTTTATAAAAATAATGAATATGTAAAAAATTTAGATGAATTGACTTTA
    sequenceTools extractor -fastq NAIonXpress_3.fastq -id ~/SeekDeep/extractor_ids/pfama1.id -multiplex -checkComplement -variableStart 40 -contamination -compareSeq TTTGGTAAAGGTATAATTATTGAGAATTCAAATACTACTTTTTTAACACCGGTAGCTACGGGAAATCAAGATTTAAAAGATGGAGGTTTTGCTTTTCCTCCAACAGAACCTCTTATGTCACCAATGACATTAAATGTTATGAGAGATTTTTATAAAAATAATGAATATGTAAAAAATTTAGATGAATTGACTTTA
    sequenceTools extractor -fastq NAIonXpress_4.fastq -id ~/SeekDeep/extractor_ids/pfama1.id -multiplex -checkComplement -variableStart 40 -contamination -compareSeq TTTGGTAAAGGTATAATTATTGAGAATTCAAATACTACTTTTTTAACACCGGTAGCTACGGGAAATCAAGATTTAAAAGATGGAGGTTTTGCTTTTCCTCCAACAGAACCTCTTATGTCACCAATGACATTAAATGTTATGAGAGATTTTTATAAAAATAATGAATATGTAAAAAATTTAGATGAATTGACTTTA
    sequenceTools extractor -fastq NAIonXpress_5.fastq -id ~/SeekDeep/extractor_ids/pfama1.id -multiplex -checkComplement -variableStart 40 -contamination -compareSeq TTTGGTAAAGGTATAATTATTGAGAATTCAAATACTACTTTTTTAACACCGGTAGCTACGGGAAATCAAGATTTAAAAGATGGAGGTTTTGCTTTTCCTCCAACAGAACCTCTTATGTCACCAATGACATTAAATGTTATGAGAGATTTTTATAAAAATAATGAATATGTAAAAAATTTAGATGAATTGACTTTA
    sequenceTools extractor -fastq NAIonXpress_6.fastq -id ~/SeekDeep/extractor_ids/pfama1.id -multiplex -checkComplement -variableStart 40 -contamination -compareSeq TTTGGTAAAGGTATAATTATTGAGAATTCAAATACTACTTTTTTAACACCGGTAGCTACGGGAAATCAAGATTTAAAAGATGGAGGTTTTGCTTTTCCTCCAACAGAACCTCTTATGTCACCAATGACATTAAATGTTATGAGAGATTTTTATAAAAATAATGAATATGTAAAAAATTTAGATGAATTGACTTTA

Here's more complexity - we want to initially cluster just the LDB (individuals, not pools) so that we can get a bead on which haplotypes are the most common in the patients. After this, we'll cluster the mosqs but using the popUIDs from the LDB clustering. So, first make `makesampledirectories` for clustering, then, after clustering, I'll transfer the ldb and mosq samples to their respective folders:

    sequenceTools makesampledirectories -file names.tab.txt -dout clustering_all

Next, `qluster`:

    cd ~/SeekDeep/Jess/2015_08_05_PfAMA1/trimmed_MSAMA_07_AGTCAA_L001_R1_001_extractor_2015-08-10_15.24/NAIonXpress_1*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -noHomopolymerWeighting -additionalOut ~/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_all/locationByIndex/1.tab.txt
    cd ../NAIonXpress_2*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -noHomopolymerWeighting -additionalOut ~/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_all/locationByIndex/2.tab.txt
    cd ../NAIonXpress_3*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -noHomopolymerWeighting -additionalOut ~/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_all/locationByIndex/3.tab.txt
    cd ../NAIonXpress_4*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -noHomopolymerWeighting -additionalOut ~/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_all/locationByIndex/4.tab.txt
    cd ../NAIonXpress_5*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -noHomopolymerWeighting -additionalOut ~/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_all/locationByIndex/5.tab.txt
    cd ../NAIonXpress_6*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -noHomopolymerWeighting -additionalOut ~/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_all/locationByIndex/6.tab.txt

Next, move the LDB samples to their own folder, and move the mosquito samples to their own folder:

    mkdir clustering_ldb
    mv clustering_all/*LDB clustering_ldb/
    
    mkdir clustering_mosq
    mv clustering_all/*D1* clustering_mosq/
    mv clustering_all/*GAM clustering_mosq/ # 2015-09-02 Jess wants gametocyte samples here too

`processClusters` on the LDB samples with and without keeping chimeras. Also, `-condensedCollapse` is on by default now, so I can take that flag out. Also, since I included the flag `-markChimeras` in the `qluster` step, I don't have to include it here:

    cd clustering_ldb
    sequenceTools processClusters -fastq output.fastq -par ~/SeekDeep/param_files/strict_nothingAtAll -population
    sequenceTools processClusters -fastq output.fastq -par ~/SeekDeep/param_files/strict_nothingAtAll -population -keepChimeras

Then run `processClusters` on the mosquito samples with and without keeping chimeras. Also, want to use the popUIDs from the prior run, so include the `-previousPop [PreviousPopSeqFile]` flag and use the LDB clustering without chimeras:

    sequenceTools processClusters -fastq output.fastq -par ~/SeekDeep/param_files/strict_nothingAtAll -population -previousPop ~/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_ldb/clusters_2015-08-20_11.39/population/PopUID.fastq
    sequenceTools processClusters -fastq output.fastq -par ~/SeekDeep/param_files/strict_nothingAtAll -population -previousPop ~/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_ldb/clusters_2015-08-20_11.39/population/PopUID.fastq -keepChimeras

After talking with Sujata, had a new thought about the chimeras: If a recombinant progeny is in fact made in the mosquito and if that progeny comes to be more frequent than its parents, then it'll make it through the chimera filter just fine. So a recombination event (however unlikely) that goes on to become a majority clone won't be filtered out, even if we have the chimera filter on.

Now that clustering is finished, serve it up:

    SeekDeep popClusteringViewer -resourceDirName /home/hathawan/hathaway/SeekDeepPrivate/serverResources/ -mainDir /home/parobekc/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_ldb/clusters_2015-08-20_11.39/ -name pcv12 -port 9892 -projectName PfAMA1_LDB_no_chimeras

As of late August 2015, Nick has updated his viewer. Now, do this to view:

    # make Jess a config folder for this project
    mkdir ~/SeekDeep/Jess/jess_configs
    cd ~/SeekDeep/Jess/jess_configs
    
    # then make the config files
    sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_ldb/clusters_2015-08-20_11.39/  -shortName PFAMA1LDBNOCHI  -projectName PfAMA1_LDB_no_chimeras > PFAMA1LDBNOCHI.config
    sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_ldb/clusters_2015-08-20_11.42/ -shortName PFAMA1LDBCHI -projectName PfAMA1_LDB_chimeras > PFAMA1LDBCHI.config
    sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_mosq/clusters_2015-09-02_18.25/ -shortName PfAMA1MOSQNOCHI -projectName PfAMA1_MOSQ_no_chimeras > PfAMA1MOSQNOCHI.config
    sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_mosq/clusters_2015-09-02_18.30/ -shortName PfAMA1MOSQCHI -projectName PfAMA1_MOSQ_chimeras > PfAMA1MOSQCHI.config
    
    # now serve it up
    sequenceTools popClusteringViewer -configDir /home/parobekc/SeekDeep/Jess/jess_configs/ -name pcv5 -port 9885 -resourceDirName /home/hathawan/hathaway/external/build/SeekDeepDev/serverResources/ &

    
