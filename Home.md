Welcome to the Aurora_metagenome_analysis wiki!

Workflow for the project is designated here.

#### 1. Sequencing 
Performed on a FLO-MIN106 (R9.4.1 flow cell, Oxford Nanopore Technologies) chip and using the SQK-LSK109 ligation sequencing kit. Sequencing ran from November 30 to December 2nd, 2021. Raw electrical signal level data (fast5 format) collected on the Minion was transferred to the SAGA server for downstream analysis.

#### 2. Basecalling 
The GPU mode of the guppy basecalling software within CUDA 10.2.89 was used for the particular flow cell and ligation kit used. See Guppy_Aurora.sh for details.