Deen amplified _pvmsp1_ from all of our OM samples (and possibly from our BB and KP samples as well). I think we got this information back in October 2013, but I'm not sure why there's October 16 and October 25 data dumps, both which have 16 indices (which was the number of indices Deen pooled into). Based on [this](https://mail.google.com/mail/u/0/#search/natasha_butz%40med.unc.edu/141be9fac66923cb) email chain, it looks like Oct 16 was a 400bp Pf run and Oct 25 was a 200bp Pv run... so going to go with Oct 25.

Do the extractions:
```
cd extractions
for i in 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16
do
sequenceTools extractor -fastq ~/SeekDeep/ChristianP/2016_02_01_DeenPvmsp1MOI/symlinks/IonXpress_0$i.fastq -id ~/SeekDeep/extractor_ids/pvmsp1.id -multiplex -checkComplement -minLen 100 -maxLen 300
done
```

Make Sample Directories:
```
cd ..
sequenceTools makesampledirectories -file names.tab.txt -dout clustering
```

Do the clustering:
```
cd extractions
for i in 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16
do
cd IonXpress_0$i* 
sequenceTools batchThreaded -numThreads 4 -run qluster -ending fastq -fastq THIS -par ~/SeekDeep/param_files/454_it_lkmer2 -ionTorrent -alninfodir alnMaster -dout THIS_qlusterOUT -markChimeras -runcutoff 0.2% -additionalOut ~/SeekDeep/ChristianP/2016_02_01_DeenPvmsp1MOI/clustering/locationByIndex/$i*
cd ..
done
```

Would be nice to include a groupingsFile with FWS data in it:
```
SeekDeep processClusters -fastq output.fastq -par /home/hathawan/parameters_files/strict_noErrors_onlyHruns -alnInfoDir alnCache -dout finalResults -population --groupingsFile ../groupingsFile.tab.txt 
```

For now, make the viewer files:
```
sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/ChristianP/2016_02_01_DeenPvmsp1MOI/clustering/clusters_2016-02-01_14.10/  -shortName DeenPvmsp1MOI  -projectName DeenPvmsp1MOI > DeenPvmsp1MOI.config
```

Then serve it up:
```
sequenceTools popClusteringViewer -configDir /home/parobekc/SeekDeep/Jess/jess_configs/ -name pcv5 -port 9885 -resourceDirName /home/hathawan/hathaway/external/build/SeekDeepDev/serverResources/ &
```