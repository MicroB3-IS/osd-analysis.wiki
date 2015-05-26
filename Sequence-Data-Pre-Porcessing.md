********
# documentation in [progress see isssue for details](/MicroB3-IS/osd-analysis/issues/13)
********
# Overview

**Definition:** pre-processing is defined as the process in which a subset of the original raw sequence data is created which fulfills defined sequence quality criteria, suitable for further analyses.

**Intent:** The goal of formalizing this workflow is to provide all OSD participants (and the whole scientific community) with a single, quality-controlled dataset in order to ensure comparability and repeatability  of analysis results.

**Scope:** The workflow covers both amplicon (i.e. 16/18S rDNA) and shotgun (i.e. metagenome) data sequenced with Illumina MiSeq.

**Input:** Sequences ‘as they come out of the sequencing machine. More specifically, no filtering of any kind (e.g. quality, length) has been done yet.

**Output:** The output of the workflow will be a quality-controlled dataset, ready for analysis (e.g. SILVAngs, MG-Traits, MG-Portal among others). 
For amplicon data the output files are  merged read pairs per sample. 
For shotgun data the output files are  non-merged reads per sample. See notes below for more details.

# Illumina pre-processing workflow
## ‘raw’ and ‘workable’ datasets 

We provide two versions for both amplicon and metagenome datasets:

1. ‘raw’ version only includes initial Quality Control (OC) and demultiplexing. 
The ‘raw’ version is intended for advanced users who might (1) have their own pre-processing pipelines or (2) prefer to use different tools and parameters than the ones chosen by the OSD Analysis Team.

2. ‘workable’ version is the one resulting at the end of the pre-processing workflow. The ‘workable’ version will be used for all further analyses in the consortium. This version should be recommended as it guarantees comparability results and be in the foreground of the ENA record (or any other dissemination channel).
