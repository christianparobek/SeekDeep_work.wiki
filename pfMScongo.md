Want to see whether deep sequencing microsatellites is an OK thing to do. Pooled 6 microsatellites from various lab strains, and ran those pure and in different dilutions. Fragment sizes are all <300 bps, and used Illumina MiSeq 2x300.

Want to try clustering using:

* R1.fastq
* R2.fastq
* `pear` assemblies. This should be the highest quality data, but merging through a microsatellite repeat region might cause some problems with the repeats. And from looking at the data, there are a few merged consensus reads that are a repeat longer or shorter than most reads. 

Merged using `pear`:

    pear -f R1.fastq -r R2.fastq -o PearOutputs/name

But now we're not going to use this anymore because it introduces a potential for slippage during the merging. So, extract just the R1 reads (using `sequenceTools` rather than `SeekDeep` because we found some ). The parameters here will extract short fragments from a long read, very forgiving. Giving it a `*` in the name filename field just extracts the R1 read.

    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_01* -id sixMS.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_02* -id sixMS.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_03* -id sixMS.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_04* -id sixMS.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_05* -id sixMS.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_06* -id sixMS.id -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75

Next, `makesampledirectories`:

    sequenceTools makesampledirectories -file names.tab.txt -dout clustering

Next, `qluster` it:

    cd ~/SeekDeep/SteveM/2015_08_05_CongoMS/MSAMA_01*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/1.tab.txt
    cd ../MSAMA_02*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/2.tab.txt
    cd ../MSAMA_03*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/3.tab.txt
    cd ../MSAMA_04*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/4.tab.txt
    cd ../MSAMA_05*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/5.tab.txt
    cd ../MSAMA_06*
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../clustering/locationByIndex/6.tab.txt