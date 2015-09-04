Natalie and Sujata amplified _tcsc5d_ from blood samples. Sequenced on IT using 400bp chemistry. Set up new project folder on BIB6 at `~/SeekDeep/Natalie/2015_09_12_HIV-Chagas`.

First, we want to extract the reads. Need to lower the quality window average phred score to 20:

    SeekDeep extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/microbiome_seq_backups/2015_09_02_HIV-Chagas/IonXpress_001TCIT.fastq -id ~/SeekDeep/extractor_ids/tcsc5d.id -multiplex -checkComplement -minLen 300 -maxLen 400 -qualWindow 50,5,20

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