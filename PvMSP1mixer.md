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

Next, process the clusters. We want to use the same popUIDs as were generated when we clustered the LDB from these samples (IT reads), back in [January](https://github.com/christianparobek/SeekDeep_work/wiki/pvMosquitoes). Problem is this isn't on BIB6, so need to grab from BIB2:

    sequenceTools processClusters -fastq output.fastq -par ~/SeekDeep/param_files/strict_nothingAtAll -population -previousPop /nfs/home@bib2/parobekc/SeekDeep_work/jess_projects/2015_01_27_PvMosquitoes/clustering_both_runs/clusters_2015-09-02_19.55/population/PopUID.fastq

UPDATE: (14 December 2015) The initial reclustering run had Mosq samples in it and some extra SN055 original reps with poor concordance, so I'm getting rid of those and reclustered on only clean LDB samples (see [this page](https://github.com/christianparobek/SeekDeep_work/wiki/pvMosquitoes)). So, I need to re-`processClusters`. But remember to put in the MOSQ samples that you took out of the January run. So now I'm making a subdir in the August folder `clustering/clustering_with_IT_mosq` that I'm going to put all the MOSQ from the IT run (January) and the Illumina run (August) and cluster them all together. Remember to take the `SN003` MOSQ Run1s out!

    sequenceTools processClusters -fastq output.fastq -par ~/SeekDeep/param_files/strict_nothingAtAll -population -previousPop /nfs/home@bib2/parobekc/SeekDeep_work/jess_projects/2015_01_27_PvMosquitoes/clustering_both_runs/LDB_only/clusters_2015-12-14_14.54/population/PopUID.fastq

Now, set up a viewer to get it going:

```
# navigate to Jess' config folder where I'll host projects from
cd ~/SeekDeep/Jess/jess_configs

# then make the config files
sequenceTools genProjectConfig -mainDir /nfs/home@bib2/parobekc/SeekDeep_work/jess_projects/2015_01_27_PvMosquitoes/clustering_both_runs/clusters_2015-09-02_19.55/ -shortName PVMSP1LDBNOCHI  -projectName PvMSP1_LDB_no_chimeras > PVMSP1LDBNOCHI.config
sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Jess/2015_08_05_PvMSP1/R1/clustering/clusters_2015-09-02_19.59/ -shortName PVMSP1MOSQNOCHI  -projectName PvMSP1_MOSQ_no_chimeras > PVMSP1MOSQNOCHI.config

UPDATE: Remake the config files on 14 December 2015

sequenceTools genProjectConfig -mainDir /nfs/home@bib2/parobekc/SeekDeep_work/jess_projects/2015_01_27_PvMosquitoes/clustering_both_runs/LDB_only/clusters_2015-12-14_14.54/ -shortName PVMSP1LDBNOCHI_v2  -projectName PvMSP1_LDB_no_chimeras_v2 > PVMSP1LDBNOCHI_v2.config
sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Jess/2015_08_05_PvMSP1/R1/clustering/clustering_with_IT_mosq/clusters_2015-12-14_16.14/ -shortName PVMSP1MOSQNOCHI_v2  -projectName PvMSP1_MOSQ_no_chimeras_v2 > PVMSP1MOSQNOCHI_v2.config
```

Then need to serve up this config folder if it's not already:

    sequenceTools popClusteringViewer -configDir /home/parobekc/SeekDeep/Jess/jess_configs/ -name pcv5 -port 9885 -resourceDirName /home/hathawan/hathaway/external/build/SeekDeepDev/serverResources/ &