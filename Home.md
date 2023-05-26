Welcome to the Aurora_metagenome_analysis wiki!

Workflow for the project is designated here.

#### 1. Sequencing 
Performed on a FLO-MIN106 (R9.4.1 flow cell, Oxford Nanopore Technologies) chip and using the SQK-LSK109 ligation sequencing kit. Sequencing ran from November 30 to December 2nd, 2021. Raw electrical signal level data (fast5 format) collected on the Minion was transferred to the SAGA server for downstream analysis.

#### 2. Basecalling 
The GPU mode of the guppy basecalling software within CUDA 10.2.89 was used for the particular flow cell and ligation kit used. See Guppy_Aurora.sh for details.

#### 3. Run statistics and plots
The basecalled reads are exported from Guppy as fastq files. The sequence_summary file exported by Guppy is also usable to run statistics on to get a more detailed view of the sequence results. 

We use NanoStat and NanoPlot (see NanoStat.sh and NanoPlot_filt.sh for SAGA script details).
```
NanoStat --summary sequencing_summary.txt > nanostat_BS01.txt
NanoPlot --summary sequencing_summary.txt
```

#### 4. Filter reads
We choose a filter of 1000 bp to filter the sequences. NanoFilt is used for this (see NanoFilt.sh for SAGA script details).
```
NanoFilt BS01_cat.fastq -l 1000 > BS01_filt.fastq
```
#### 5. Assembly
The reads were assembled using metaflye.

#### 6. Stats on the assembky
Assessed by metaQUAST

#### 7. Binning 
Started with MetaBat2. Then will move on to the other binning softwares. 
Had to change the details for MetaBat2 for it to recover more bins from the Nanopore sample. Went from 6 to 87 bins btw 97% similar, down to 90% similar.

#### Taxonomic assignment with gtdbtk
```
GTDBTK_DATA_PATH="/export/dahlefs/work/Databases/2021-06-14_gtdbtk/"
```

#### AAI comparisons and clustering
https://github.com/endixk/EzAAI

