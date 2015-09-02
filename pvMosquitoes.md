Clustering begun December 2014. Included the PCR controls (nested forked vs nested parallel). All samples run in duplicate. Most samples provided excellent concordance between technical replicates, but a couple did not (SN003 and SN055). Specifically, SN003-D1D9-M showed 99/1 % in one rep and 73/27 % split in the other... poor concordance between runs. SN055-LDB also showed big problems, with the worst offending haplotype appearing at 1% in one rep and 40% in the other rep. Guess this is why we do reps. Seems to me like it's a problem with the clustering, but after much troubleshooting we couldn't figure out what - if anything - was going wrong with the clustering process.

So, Sujata resubmitted another lane to UNC microbiome IT in January, and we just got data back (27 Jan 2015). This run includes redo's of SN003-D1D9-M and SN055-LDB Want to cluster Dec and Jan's runs together. 

First, extract into the `2015_01_27_PvMosquitoes` directory:

    sequenceTools extractor -fastq /data/bailey/juliano_lab/sequence_reads/microbiome_seq_backups/2015_01_26_Jess_PvMSP1/IonXpress_001.R_2015_01_26_13_55_04_user_Sujata.fastq -id ../pvmsp1_multiplex_for22.id -multiplex -checkComplement -minLen 100 -maxLen 300
    sequenceTools extractor -fastq /data/bailey/juliano_lab/sequence_reads/microbiome_seq_backups/2015_01_26_Jess_PvMSP1/IonXpress_002.R_2015_01_26_13_55_04_user_Sujata.fastq -id ../pvmsp1_multiplex_for22.id -multiplex -checkComplement -minLen 100 -maxLen 300
    sequenceTools extractor -fastq /data/bailey/juliano_lab/sequence_reads/microbiome_seq_backups/2015_01_26_Jess_PvMSP1/IonXpress_003.R_2015_01_26_13_55_04_user_Sujata.fastq -id ../pvmsp1_multiplex_for22.id -multiplex -checkComplement -minLen 100 -maxLen 300
    sequenceTools extractor -fastq /data/bailey/juliano_lab/sequence_reads/microbiome_seq_backups/2015_01_26_Jess_PvMSP1/IonXpress_004.R_2015_01_26_13_55_04_user_Sujata.fastq -id ../pvmsp1_multiplex_for22.id -multiplex -checkComplement -minLen 100 -maxLen 300

We're seeing ~56% barcoded reads extracting and passing all initial quality checks. This amounts to ~180K+ reads per IT Index, and 10K+ per barcode.

Next, need to `makesampledirectories` to create extra outputs for the clustering step:

    sequenceTools makesampledirectories -file names.tab.txt -dout clustering

Next, run the `qluster` process. The parameters I specify in this file are what Nick recommended for IT clustering as of Dec 2014:

    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/Index_1.tab.txt
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/Index_2.tab.txt
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/Index_3.tab.txt
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/Index_4.tab.txt

Now, want to do `processclusters`:

    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -markChimeras -condensedCollapse

Now, it looks like the problems we observed in SN003 and SN055 were perhaps results of jackpotting in the original PCR. Things look better now...

On September 2, 2015 I'm coming back to recluster, since this clustering file seems not to work with Nick's new viewer. `-markChimeras` isn't necessary because we already called it in `qluster` and `-condensedCollapse` is now default. Also, have to grab the parameter files from Nick's directory on BIB6 since that's where they live now:

    sequenceTools processClusters -fastq output.fastq -par /nfs/home@bib6/hathawan/parameters_files/strict_noErrors_onlyHruns -population