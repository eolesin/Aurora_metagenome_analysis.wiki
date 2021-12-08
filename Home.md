Welcome to the Aurora_metagenome_analysis wiki!

Workflow for the project is designated here.

#### 1. Sequencing performed on a FLO-MIN106 (R9.4.1 flow cell, Oxford Nanopore Technologies) chip and using the SQK-LSK109 ligation sequencing kit. Sequencing ran from November 30 to December 2nd, 2021.

#### 2. Raw electrical signal level data (fast5 format) collected on the Minion was transferred to the SAGA server for downstream analysis.

#### 3. Basecalling was performed using the GPU mode of the guppy basecalling software within CUDA 10.2.89. See Guppy_Aurora.sh for details.