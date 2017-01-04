# Introduction

Purpose of this guide is to give a consolidated and authoritative overview of the data from OSD 2015. 
After reading this guide, you should:
* have an overview of which data from OSD 2015 is available and how to access it
* understand how the data was generated
* be able to correctly use and interpret the data 

# Overview of Datasets

## Primers
In 2015 we started using a new primer pair, designated "alma-alma" (to be distinguished from the original, designated "osd-osd"). An overview table is available below.

| ribosomal subunit | designation | direction | label | sequence |
| :--- | :--- | :--- | :--- | :--- |
| 18S | osd | forward | TAReuk454FWD1 | 5′-CCAGCASCYGCGGTAATTCC-3′ |
| 18S | osd | reverse | TAReukREV3_modified | 5'-ACTTTCGTTCTTGATYRATGA-3' |
| 16S | alma | forward | 515F-Y | 5'-GTGYCAGCMGCCGCGGTAA-3' |
| 16S | alma | reverse | 926R | 5'-CCGYCAATTYMTTTRAGTTT-3' |
| 16S | osd | forward | 515F | 5'-GTGCCAGCMGCCGCGGTAA-3' |
| 16S | osd | reverse | 806R | 5'-GGACTACHVGGGTWTCTAAT-3' | 

## 16S
* OSD 2015 (alma-alma)
* MYOSD 2015 (alma-alma)
* OSD 2014 (alma-alma) - re-sequencing of the OSD 2014 samples with the new primer pair for comparability

## 18S
* OSD 2015 (osd-osd)

## Technical samples
Several Blanks, a staggered community and a even community samples were sequenced with 16S alma-alma and osd-osd primers as controls.

**NOTE:** The technical samples were include in some (but not all) SILVAngs analyses. PLease consult the section SILVAngs Analysis for more detail.

# Sequence data
## Access
All sequence datasets (both raw and workable) are available here:
* OSD 2015 16S alma-alma: [raw](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2015%2Fosd%2Fdatasets%2Fraw%2Frdna%2Falma-alma) - [workable](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2015%2Fosd%2Fdatasets%2Fworkable%2Frdna%2Falma-alma)
* MyOSD 2015 16S alma-alma: [raw](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2015%2Fmyosd%2Fdatasets%2Fraw%2Frdna%2Falma-alma) - [workable](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2015%2Fmyosd%2Fdatasets%2Fworkable%2Frdna)
* OSD 2015 18S osd-osd: [raw](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2015%2Fosd%2Fdatasets%2Fraw%2Frdna%2Fosd-osd) - [workable](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2015%2Fosd%2Fdatasets%2Fworkable%2Frdna%2Fosd-osd)
* OSD 2014 16S alma-alma: [raw](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2014%2Fosd2014_alma-alma%2Fdatasets%2Fraw%2Frdna) - [workable](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2014%2Fosd2014_alma-alma%2Fdatasets%2Fworkable%2Frdna)
* Technical samples: [raw](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2015%2Ftechnical%2Fraw%2Frdna) - [workable](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2015%2Ftechnical%2Fworkable%2Frdna)

All sequence data will be submitted for long-term archival to the [European Nucleotide Archive (ENA)](http://www.ebi.ac.uk/ena/) (see ENA umbrella project [PRJEB5129](http://www.ebi.ac.uk/ena/data/view/PRJEB5129) and/or [OSD 2014 Data Guide](OSD 2014 Data Guide)), once the manual curation of the contextual data is finalized (see section [Contextual Data](#Contextual Data) for more detail).

## Pre-processing 
The pre-processsing was done using the same workflow as in 2014 with minor modifications - see [Sequence Data Pre Processing](Sequence Data Pre Processing)

# Contextual Data
The contextual data for OSD 2015 and MyOSD 2015 is currently being manually curated.

# SILVAngs Analysis
The SILVAngs analysis was carried out with SILVA version 123.1 as a reference. The results can be found here:

* [OSD 2015 16S alma-alma](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2015%2Fosd%2Fsilva-ngs%2F16s%2Flgc%2Falma-alma) (all six technical samples included in the analysis)
* [MyOSD 2015 16S alma-alma](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2015%2Fmyosd%2Fsilva-ngs%2F16s%2Flgc%2Falma-alma) (all six technical samples included in the analysis)
* [OSD 2015 18S osd-osd](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2015%2Fosd%2Fsilva-ngs%2F18s%2Flgc%2Fosd-osd) (**WARNING** all six technical samples included in the analysis; however technical samples are 16S whereas this dataset is 18S)
* [OSD 2014 16S alma-alma](https://owncloud.mpi-bremen.de/index.php/s/RDB4Jo0PAayg3qx?path=%2F2014%2Fosd2014_alma-alma%2Fsilva-ngs)
