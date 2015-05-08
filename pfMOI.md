Clustering begun April 2015. All samples run in duplicate.  

First, download the files from Natasha onto Babybib:

    wget -r --no-parent --ftp-user=<username> --ftp-password=<password> </path/to/natasha/computer>

Next, extract into the `2015_04_20_PfMOI` directory, using these parameters:

    sequenceTools extractor -fastq /data/bailey/juliano_lab/sequence_reads/microbiome_seq_backups/2015_04_20_PfAMA1/<indexed.fastq> -id ../pfama1_multiplex_for22.id -multiplex -checkComplement -minLen 100 -maxLen 400 -qualWindow 50,5,20

We are seeing ~30% or more good reads extracted for each MID for each index, giving us a couple hundred to a couple thousand reads per sample. This should hopefully be enough for Jess/Sujata's purposes.

Next, need to makesampledirectories to create extra outputs for the clustering step:

    sequenceTools makesampledirectories -file names.tab.txt -dout clustering

Next, similar to the pvMosquitoes project, we want to `qluster` the reads within each extracted folder:

    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/Index_1.tab.txt
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/Index_2.tab.txt
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/Index_3.tab.txt
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/Index_4.tab.txt 
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/Index_5.tab.txt
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/Index_6.tab.txt
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/Index_7.tab.txt

Now, move into the clustering output folder and do `processclusters`:

    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -markChimeras -condensedCollapse

The above requires all expected runs to be present before it will include it in the population clustering. Since Sujata and Jaymin are expecting some MIDs to fail, I'll run it again with the following option:

    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -markChimeras -condensedCollapse -runsRequired 1

The 3D7 controls that were supposed to be in Index MID 13 and 14 didn't show up... they weren't even extracted. Also, most seqs map to AMA1 100%, but there are some that seem to be weird _Anopheles dirus_ chimeras. So, Nick told me about a flag for the `extractor` called `-compareSeq` which you can feed a plain-text file with a _pfama1_ sample on the first line. This will compare extracted seqs to this reference and only keep seqs that roughly match.

So, rerun from the extractor step, except using this extractor command line:

    sequenceTools extractor -fastq /data/bailey/juliano_lab/sequence_reads/microbiome_seq_backups/2015_04_20_PfAMA1/<indexed.fastq> -id ../pfama1_multiplex_for22.id -multiplex -checkComplement -minLen 100 -maxLen 400 -qualWindow 50,5,20 -contamination -compareSeq pfama1sample.txt

Or could run this, where we give `-compareSeq` the actual _pfama1_ sequence we want to use:

    sequenceTools extractor -fastq /data/bailey/juliano_lab/sequence_reads/microbiome_seq_backups/2015_04_20_PfAMA1/IonXpress_002.R_2015_04_17_13_40_23_user_Sujata2.fastq -id ../pfama1_multiplex_for22.id -multiplex -checkComplement -minLen 100 -maxLen 400 -qualWindow 50,5,20 -contamination -compareSeq TTTGGTAAAGGTATAATTATTGAGAATTCAAATACTACTTTTTTAACACCGGTAGCTACGGGAAATCAAGATTTAAAAGATGGAGGTTTTGCTTTTCCTCCAACAGAACCTCTTATGTCACCAATGACATTAAATGTTATGAGAGATTTTTATAAAAATAATGAATATGTAAAAAATTTAGATGAATTGACTTTA