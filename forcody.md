First we want to "extract" the reads, but the reads don't have extra barcodes on them, so skip that step.

```
SeekDeep extractor -fastq /data/home/parobekc/codys_data/test1gB.fastq -id gB.id -qualWindow 50,5,30 -checkComplement -variableStart
```

So, for some reason all these reads are failing the forward read step, even though they're good matches. In the meantime, go ahead and begin clustering.

```
SeekDeep qluster -fastq /data/home/parobekc/codys_data/test1gB.fastq -par illumina_lkmer2 -markchimeras
```

For processing the cluster
```
sequenceTools processClusters -fastq output.fastq -par ../illumina_lkmer2
```

Create config file:
```
sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/Jess/2015_08_05_PfAMA1/clustering_ldb/clusters_2015-08-20_11.39/  -shortName PFAMA1LDBNOCHI  -projectName PfAMA1_LDB_no_chimeras > PFAMA1LDBNOCHI.config
```


