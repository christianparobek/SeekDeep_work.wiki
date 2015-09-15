#####03 September 2015

Natalie and Sujata amplified _tcsc5d_ from blood samples. Sequenced on IT using 400bp chemistry. Set up new project folder on BIB6 at `~/SeekDeep/Natalie/2015_09_12_HIV-Chagas`.

First, we want to extract the reads. Need to lower the quality window average phred score to 20:

    SeekDeep extractor -id ~/SeekDeep/extractor_ids/tcsc5d.id -multiplex -checkComplement -minLen 300 -maxLen 400 -qualWindow 50,5,20 -fastq /data/bailey/julianoCollaboration/sequence_reads/microbiome_seq_backups/2015_09_02_HIV-Chagas/IonXpress_001TCIT.fastq

Next, `makesampledirectories`:

    sequenceTools makesampledirectories -file names.tab.txt -dout clustering

Now, `qluster` it:

    cd IonXpress_001*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -ionTorrent -additionalOut ../clustering/locationByIndex/1.tab.txt
    cd ../IonXpress_002*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -ionTorrent -additionalOut ../clustering/locationByIndex/2.tab.txt
    cd ../IonXpress_003*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -ionTorrent -additionalOut ../clustering/locationByIndex/3.tab.txt
    cd ../IonXpress_004*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -ionTorrent -additionalOut ../clustering/locationByIndex/4.tab.txt
    cd ../IonXpress_005*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -ionTorrent -additionalOut ../clustering/locationByIndex/5.tab.txt
    cd ../IonXpress_006*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -ionTorrent -additionalOut ../clustering/locationByIndex/6.tab.txt

Now, `processClusters`:

    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -condensedCollapse

Now, launch the viewer:

    # make Natalie a config folder for this project
    mkdir ~/SeekDeep/Natalie/natalie_configs
    cd ~/SeekDeep/Natalie/Natalie_configs
    
    # then make the config file
    sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Natalie/2015_09_12_HIV-Chagas/clustering/clusters_2015-09-04_09.54/ -shortName tcsc5d-HIVChagas -projectName tcsc5d-HIVChagas > tcsc5d-HIVChagas.config
    
    # now serve it up
    sequenceTools popClusteringViewer -configDir /home/parobekc/SeekDeep/Natalie/natalie_configs/ -name pcv6 -port 9886 -resourceDirName /home/hathawan/hathaway/external/build/SeekDeepDev/serverResources/ &

Looks like we're messy through homopolymers and in the last 30 bases or so. So, trim the extracted sequences and try another parameter file that might allow for clustering through homopolymers. First try clustering the homopolymers better and see if that fixes things. If not, then trim and cluster:

    cd IonXpress_001*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/454_it_lkmer2 -ionTorrent -additionalOut ../clustering/locationByIndex/1.tab.txt
    cd ../IonXpress_002*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/454_it_lkmer2 -ionTorrent -additionalOut ../clustering/locationByIndex/2.tab.txt
    cd ../IonXpress_003*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/454_it_lkmer2 -ionTorrent -additionalOut ../clustering/locationByIndex/3.tab.txt
    cd ../IonXpress_004*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/454_it_lkmer2 -ionTorrent -additionalOut ../clustering/locationByIndex/4.tab.txt
    cd ../IonXpress_005*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/454_it_lkmer2 -ionTorrent -additionalOut ../clustering/locationByIndex/5.tab.txt
    cd ../IonXpress_006*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/454_it_lkmer2 -ionTorrent -additionalOut ../clustering/locationByIndex/6.tab.txt

Now, `processClusters` and make a config file:

    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -condensedCollapse
    sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Natalie/2015_09_12_HIV-Chagas/clustering/clusters_2015-09-04_13.09/ -shortName tcsc5d-HIVChagas-2 -projectName tcsc5d-HIVChagas-2 > tcsc5d-HIVChagas-2.config

#####03 September 2015
There's lots of homopolymer mess in these reads. Talked to Nick and he suggested making a few changes:

*Try `-lower upper` during `qluster`
*Try `-gapRight 5,1` during `qluster`
*Try trimming the read ends

So, go ahead and `qluster again`:

    ## Make the sample directories
    sequenceTools makesampledirectories -file names.tab.txt -dout clustering

    ## qluster
    for index in {1..6}
    do
    cd IonXpress_00$index*
    sequenceTools batch -run qluster -ending fastq -lower upper -alninfodir alnMaster -fastq THIS -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -ionTorrent -additionalOut ../clustering/locationByIndex/$index.tab.txt
    cd ..
    done
    
    ## now processClusters
    cd clustering
    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -condensedCollapse
    
    ## now make the config file
    sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Natalie/2015_09_12_HIV-Chagas/clustering/clusters_2015-09-09_08.39/ -shortName tcsc5d-HIVChagas-upperlower -projectName tcsc5d-HIVChagas-upperlower > ../../natalie_configs/tcsc5d-HIVChagas-upperlower.config

This is better, but still messy at the end and still an extra di-T vs mono-T throwing everything off near the beginning for PopUID.01 and PopUID.02. So, go ahead and `qluster again` but add `-gapRight 5,1`:

    ## Make the sample directories
    sequenceTools makesampledirectories -file names.tab.txt -dout clustering

    ## qluster
    for index in {1..6}
    do
    cd IonXpress_00$index*
    sequenceTools batch -run qluster -ending fastq -lower upper -gapRight 5,1 -alninfodir alnMaster -fastq THIS -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -ionTorrent -additionalOut ../clustering/locationByIndex/$index.tab.txt
    cd ..
    done
    
    ## now processClusters
    cd clustering
    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -condensedCollapse
    
    ## now make the config file
    sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Natalie/2015_09_12_HIV-Chagas/clustering/clusters_2015-09-09_08.39/ -shortName tcsc5d-HIVChagas-upperlower -projectName tcsc5d-HIVChagas-upperlower > ../../natalie_configs/tcsc5d-HIVChagas-upperlower.config

The `-lower upper -gapRight` parameter didn't seem to make any improvements over `-lower upper`, so just stick with `-lower upper`. I now want to trim the last 30 bases off each read.

    # move into each index directory
    for index in {1..6}
    do
    cd IonXpress_00$index*
    
    # trim ends of all fastqs in this dir
    for file in `ls | grep fastq`
    do
    sequenceTools trimReads -endBases 30 -fastq $file
    done
    mkdir trimmed
    mv trimmed_* trimmed/
    
    cd ..
    done

Now `qluster` the trimmed reads:

    ## Make the sample directories
    sequenceTools makesampledirectories -file names.tab.txt -dout clustering

    ## qluster
    for index in {1..6}
    do
    cd IonXpress_00$index*/trimmed
    sequenceTools batch -run qluster -ending fastq -lower upper -alninfodir alnMaster -fastq THIS -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -ionTorrent -additionalOut /data/home/parobekc/SeekDeep/Natalie/2015_09_12_HIV-Chagas/clustering/locationByIndex/$index.tab.txt
    cd ../..
    done
    
    ## now processClusters
    cd clustering
    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -condensedCollapse

    ## now make the config file
    sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Natalie/2015_09_12_HIV-Chagas/clustering/clusters_2015-09-10_13.42/ -shortName tcsc5d-HIVChagas-trimmed30-upperlower -projectName tcsc5d-HIVChagas-trimmed30-upperlower > ../../natalie_configs/tcsc5d-HIVChagas-trimmed30-upperlower.config

This seems to be worse, as the low frequency homopolymers are popping back out. Not sure if this will work, but try trimming 40 back, as there's some mess in there at the end still.

    # move into each index directory
    for index in {1..6}
    do
    cd IonXpress_00$index*
    
    # trim ends of all fastqs in this dir
    for file in `ls | grep fastq`
    do
    sequenceTools trimReads -endBases 40 -fastq $file
    done
    mkdir trimmed
    mv trimmed_* trimmed/
    
    cd ..
    done

Now `qluster` the trimmed reads:

    ## Make the sample directories
    sequenceTools makesampledirectories -file names.tab.txt -dout clustering

    ## qluster
    for index in {1..6}
    do
    cd IonXpress_00$index*/trimmed
    sequenceTools batch -run qluster -ending fastq -lower upper -alninfodir alnMaster -fastq THIS -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -ionTorrent -additionalOut /data/home/parobekc/SeekDeep/Natalie/2015_09_12_HIV-Chagas/clustering/locationByIndex/$index.tab.txt
    cd ../..
    done
    
    ## now processClusters
    cd clustering
    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -condensedCollapse

    ## now make the config file
    sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Natalie/2015_09_12_HIV-Chagas/clustering/clusters*/ -shortName tcsc5d-HIVChagas-trimmed40-upperlower -projectName tcsc5d-HIVChagas-trimmed40-upperlower > ../../natalie_configs/tcsc5d-HIVChagas-trimmed40-upperlower.config


Trimming 40 off the end helped a lot. But still having trouble with a very low quality base (phred score of 4 ish) appearing in the most frequent haplotype and throwing things out of frame. It's not in a homopolymer run. Nick just added a bit to his program to trim out such bases, so I'm rerunning to see what we get.

Now `qluster` the trimmed reads:

    ## Make the sample directories
    sequenceTools makesampledirectories -file names.tab.txt -dout clustering

    ## qluster
    for index in {1..6}
    do
    cd IonXpress_00$index*/trimmed
    sequenceTools batch -run qluster -ending fastq -lower upper -alninfodir alnMaster -fastq THIS -markchimeras -par /home/hathawan/parameters_files/gradualCollapse_lowKmer2_startNoKmer -ionTorrent -qualTrim 4 -additionalOut /data/home/parobekc/SeekDeep/Natalie/2015_09_12_HIV-Chagas/clustering/locationByIndex/$index.tab.txt
    cd ../..
    done
    
    ## now processClusters
    cd clustering
    sequenceTools processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -population -alnInfoDir alnCache -qualTrim 3

    ## now make the config file
    sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Natalie/2015_09_12_HIV-Chagas/clustering/clusters*/ -shortName tcsc5d-HIVChagas-trimmed40-upperlower-badfix -projectName tcsc5d-HIVChagas-trimmed40-upperlower-badfix > ../../natalie_configs/tcsc5d-HIVChagas-trimmed40-upperlower-badfix.config