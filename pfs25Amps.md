Clustering begun June 2015 and done on BIB6. All samples run in duplicate, I think.

First, download the files onto the UMass server:

    wget -r --no-parent --ftp-user=<username> --ftp-password=<password> </path/to/files/from/Natasha>

Next, extract into the `2015_06_24_Pfs25` directory using:

    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/microbiome_seq_backups/2015_06_24_Pfs25/nomatch.R_2014_11_02_16_54_59_user_Pfs25.fastq -id pfs25_multiplex.id -multiplex -checkComplement -minLen 100 -maxLen 400 -qualWindow 50,5,20 -noReverse

When I added `-noReverse`, we went from 12% good reads extracted to 75% good reads extracted. Most reads were failing the reverse primer filter. Removing the `-minLen`, `-maxLen`, and `-noReverse` gave the worst results.

Next, make folder names for the `processClusters` step:

    sequenceTools makesampledirectories -file names.tab.txt -dout clustering

Next, do the individual sample clustering:

    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/1.tab.txt

Next, move into the clustering output folder and do the multiple sample clustering:

    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -markChimeras -condensedCollapse

