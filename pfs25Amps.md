####June 2015
Clustering begun June 2015 and done on BIB6. All samples run in duplicate, I think.
    sequenceTools makesampledirectories -file names.tab.txt -dout clustering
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

This gave the result such that each deep-seq'd pool had only one haplotype, and it was the same across all the pools. But when I was looking at it closer, I realized that this haplotype was only ~220 base pairs long, when the amplicon length was supposed to be 366. So I did a `fastqc` on the original FASTQ file from Natasha (which I had neglected to do the first time), and looked at the histogram of read lengths. Turns out there's a broadish peak at ~220, and a tall spike at ~360. So, I think I need to re-extract using a min-length of 325 and a max length of 375 or so.

####July 2015
Re-extract with tighter length restrictions ... want a range of 325-375 bases long:

    SeekDeep extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/microbiome_seq_backups/2015_06_24_Pfs25/nomatch.R_2014_11_02_16_54_59_user_Pfs25.fastq -id pfs25_multiplex.id -multiplex -checkComplement -minLen 325 -maxLen 375 -qualWindow 50,5,20 -noReverse

Cutting off the broad peak around ~220 severely limited number of reads per MID. Interestingly, extracting at 325-375 and 300-400 gave nearly identical results in the case of most MIDs, but for some MIDs, it bumped the % good reads up a few points. I'm going to stick with 325-375, which gives a range of 140-5800 reads per MID, with most MIDs >1000.

Next, repeat the clustering steps as above. Make folder names for the `processClusters` step:

    SeekDeep makesampledirectories -file names.tab.txt -dout clustering

Next, move into the extracted directory and do the individual sample clustering:

    SeekDeep batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/1.tab.txt

Next, move into the clustering output folder and do the multiple sample clustering:

    SeekDeep processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -markChimeras -condensedCollapse

So we're seeing a couple of interesting things here. First, the 3D7 control has four replicates. All four reps have both `popUID.0` and `popUID.1` (a problem), but two reps have `popUID.1` at 1-2%, and two reps have `popUID.1` at 25-30%. Asked Jon and he said that two of these are actually supposed to be a sequencing control (the mixture of five strains), so that makes more sense now.

Also, we're seeing a couple problems with frame shifts: A frame shift is causing Congo (which has the lowest number of reads) to not have any agreeing haplotypes between the replicates. MID1, which has 300 something reads is in frame, while MID2, which has 140 reads has two additional bases added. Also, a frameshift is leading to a false minority variant in one of the other pools.

So, fix the Sequence_Control / 3D7_Control conflation. Also, talked to Nick and he recommended trying different clustering parameters in the `processClusters` step - I have been using `strict_noErrors_onlyHruns` parameters, which only allows for a few indels in homopolymers; but Nick recommended using `strict_300`, which allows for 2 one-base indels, 1 two-base indel, and 1 low-qual mismatch. So I used `strict_300` but modified it so that it allows for 2 one-base indels and no two-base indels or low-qual mismatches:

    SeekDeep extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/microbiome_seq_backups/2015_06_24_Pfs25/nomatch.R_2014_11_02_16_54_59_user_Pfs25.fastq -id pfs25_multiplex.id -multiplex -checkComplement -minLen 325 -maxLen 375 -qualWindow 50,5,20 -noReverse
    SeekDeep makesampledirectories -file names.tab.txt -dout clustering
    SeekDeep batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/1.tab.txt
    SeekDeep processClusters -fastq output.fastq -par ../params_for_processClusters -population -markChimeras -condensedCollapse

By switching the `qluster`ing parameters, we rescued the clustering mismatch in the Congo sample, but there are now some problems at the very 3' end of the amplicon, where the bases become much lower quality. There are also a low-freqency variant (<1.7%) in 3D7, which means we'll have to throw out all other low frequency variants in these samples (<2%). To fix the problems at the end, I tried trimming 20 bases off the end of the amplicons after extraction, then reclustering, but this led to other problems. In the end, visual examination of haplotypes revealed that popUID.2 ought to be identical to popUID.0. So, here's the final workflow:

    SeekDeep extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/microbiome_seq_backups/2015_06_24_Pfs25/nomatch.R_2014_11_02_16_54_59_user_Pfs25.fastq -id pfs25_multiplex.id -multiplex -checkComplement -minLen 325 -maxLen 375 -qualWindow 50,5,20 -noReverse
    SeekDeep makesampledirectories -file names.tab.txt -dout clustering
    ## Then move into the "extractions" directory
    SeekDeep batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ~/SeekDeep/2015_06_24_Pfs25/clustering/locationByIndex/1.tab.txt
    ## Then move into the "clustering" directory
    SeekDeep processClusters -fastq output.fastq -par ../params_for_processClusters -population -markChimeras -condensedCollapse -setFracCutoff 0.02