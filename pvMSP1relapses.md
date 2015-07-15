Early Summer, 2015, Rintis' lab amplified _pvmsp1_ from soldiers who got an initial _P. vivax_ infection in the field, then had a relapse once they returned to base. As of early July, they had 77 of 200ish samples amplified in technical replicates. Proceeding with these 174 (77*2), I helped them go through the library prep process. Library prep may have gone OK, but we had perhaps inefficient ligation or PCR, as there were two peaks in the final library - one which was the size of the amplicon, and one which was ~50 bp longer, which is roughly the length of the IT adapters. All 15 indices had this, though in some the two peaks were nearly the same size and in others the adapted peak was much larger. Due to an impending time crunch, we just quantified the upper peak and pooled based on that. First attempt at sequencing on July 09 failed with reads primarily around ~25 bp. Not sure why, so trying again on July 10 with a 314 chip, and it might have worked... so will try clustering.

Upload the data to BIB6. Then extract the 15 MIDs into the `2015_07_13_PvMSP1Relapses` directory (only first MID shown):

    SeekDeep extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/eijkman_seq_backups/2015_07_13_PvMSP1Relapses/IonXpress_001.R_2014_01_01_15_58_30_user_SN2-8-ngsmalaria10Jul15.fastq -id pvmsp1_multiplex.id -multiplex -checkComplement -minLen 100 -maxLen 400 -qualWindow 50,5,20

Make additional output directories for the `processclusters` step:

    SeekDeep makesampledirectories -file names.tab.txt -dout clustering

Next, cluster using (only first MID shown):

    SeekDeep batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -klength 9 -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -parfreqs 5 -qualthreswindow 2 -runcutoff 0.2% -startwithoutsingles  -v -adjustHomopolyerRuns -qualTrim 2 -additionalOut ../clustering/locationByIndex/1.tab.txt

And process the clusters using:

    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -markChimeras -condensedCollapse

We saw no homopolymer problems using this approach. Fairly good agreement across replicates. Overall got good read coverage for most samples and replicates. A good batch of data.