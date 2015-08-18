Want to see whether deep sequencing microsatellites is an OK thing to do. Pooled 6 microsatellites from various lab strains, and ran those pure and in different dilutions. Fragment sizes are all <300 bps, and used Illumina MiSeq 2x300.

Want to try clustering using:

* R1.fastq
* R2.fastq
* `pear` assemblies. This should be the highest quality data, but merging through a microsatellite repeat region might cause some problems with the repeats. And from looking at the data, there are a few merged consensus reads that are a repeat longer or shorter than most reads. 

Merged using `pear`:

    pear -f R1.fastq -r R2.fastq -o PearOutputs/name

But now we're not going to use this anymore because it introduces a potential for slippage during the merging. So, extract just the R1 reads (using `sequenceTools` rather than `SeekDeep` because we found some ). The parameters here will extract short fragments from a long read, very forgiving. Giving it a `*` in the name filename field just extracts the R1 read.

    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_01* -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -id sixMS1.id
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_02* -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -id sixMS2.id
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_03* -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -id sixMS3.id
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_04* -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -id sixMS4.id
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_05* -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -id sixMS5.id
    sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_06* -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -id sixMS6.id

OK, this is where we depart from standard practice. Since we're clustering multiple amplicons from each sample. Nick [recommends](http://baileylab.umassmed.edu/SeekDeep/multipleAmpliconsTutorial_cmds.html#setting-up-different-target-folders) that we analyse all like targets together. So, at the level of the extracted files (`just inside 2015_08_05_CongoMS/`), make the following directories:

    mkdir 2_319 3_335 3_429 TAA81 TAA87 PfPK2

Then, move the amplicon taget files so they are all in their respective directory:

    mv *_extractor*/2_319*.fastq 2_319
    mv *_extractor*/3_335*.fastq 3_335
    mv *_extractor*/3_429*.fastq 3_429
    mv *_extractor*/TAA81*.fastq TAA81
    mv *_extractor*/TAA87*.fastq TAA87
    mv *_extractor*/PfPK2*.fastq PfPK2

Next, `makesampledirectories`. We want to analyze each target separately, so we'll have 6 `clustering` folders:

    sequenceTools makesampledirectories -file 2_319.tab.txt -dout 2_319_clustering
    sequenceTools makesampledirectories -file 3_335.tab.txt -dout 3_335_clustering
    sequenceTools makesampledirectories -file 3_429.tab.txt -dout 3_429_clustering
    sequenceTools makesampledirectories -file TAA81.tab.txt -dout TAA81_clustering
    sequenceTools makesampledirectories -file TAA87.tab.txt -dout TAA87_clustering
    sequenceTools makesampledirectories -file PfPK2.tab.txt -dout PfPK2_clustering

Next, `qluster` it:

    cd ~/SeekDeep/SteveM/2015_08_05_CongoMS/2_319/
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../2_319_clustering/locationByIndex/2_319.tab.txt
    cd ../3_335/
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../3_335_clustering/locationByIndex/3_335.tab.txt
    cd ../3_429/
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../3_429_clustering/locationByIndex/3_429.tab.txt
    cd ../PfPK2/
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../PfPK2_clustering/locationByIndex/PfPK2.tab.txt
    cd ../TAA81/
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../TAA81_clustering/locationByIndex/TAA81.tab.txt
    cd ../TAA87/
    sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -useCompPerCutOff -noHomopolymerWeighting -additionalOut ../TAA87_clustering/locationByIndex/TAA87.tab.txt