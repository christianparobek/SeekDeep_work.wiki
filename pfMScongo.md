Want to see whether deep sequencing microsatellites is an OK thing to do. Pooled 6 microsatellites from various lab strains, and ran those pure and in different dilutions. Fragment sizes are all <300 bps, and used Illumina MiSeq 2x300.

Want to try clustering using:

* R1.fastq
* R2.fastq
* `pear` assemblies. This should be the highest quality data, but merging through a microsatellite repeat region might cause some problems with the repeats. And from looking at the data, there are a few merged consensus reads that are a repeat longer or shorter than most reads. 


Merged using `pear`:


    pear -f R1.fastq -r R2.fastq -o PearOutputs/name