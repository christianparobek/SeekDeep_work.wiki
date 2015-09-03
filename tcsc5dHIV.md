Natalie and Sujata amplified _tcsc5d_ from blood samples. Sequenced on IT using 400bp chemistry. Set up new project folder on BIB6 at `~/SeekDeep/Natalie/2015_09_12_HIV-Chagas`.

First, we want to extract the reads:

    SeekDeep extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/microbiome_seq_backups/2015_09_02_HIV-Chagas/IonXpress_001TCIT.fastq -id ~/SeekDeep/extractor_ids/tcsc5d.id -multiplex -checkComplement -minLen 300 -maxLen 400