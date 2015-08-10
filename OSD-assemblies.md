The OSD analysis group provides two different kind of assemblies. 
 1. One individual assembly per OSD metagenome
 1. and one combined assembly with all OSD metagenomes.

## Combined assemblies

For the combined assemblies we used the [OSD non-merged workable dataset] (https://zarafa.mpi-bremen.de/owncloud/public.php?service=files&t=f0e297f451b9944b32f4b2366c74cde3&path=/datasets/workable/metagenomes/non-merged) for all OSD samples. We combined all reads (paired-ends and single-ends) and ran three different assemblers [IDBA-UD](http://bioinformatics.oxfordjournals.org/content/28/11/1420.full), [RAY](http://www.genomebiology.com/2012/13/12/R122) and [MEGAHIT](http://bioinformatics.oxfordjournals.org/content/31/10/1674). After analyzing the results we chose the IDBA-UD assembly.

> **TODO:** Add results page

IDBA-UD command used:

```bash
idba_ud --pre-correction --mink 21 --maxk 121 --step 22 --num_threads 64 -r OSD2014-combined_workable.I.fasta -l OSD2014-combined_workable.SR.fasta -o OSD2014-combined-assembly
```

After the assembly is done, we performed the following steps with the contigs > 500bp:

1. Map paired and single end reads using [BWA-MEM](https://github.com/lh3/bwa) short read aligner.
 
 ```bash
 bwa index OSD2014-combined-assembly-contigs.fa
 bwa mem -M -t 16 OSD2014-combined-assembly-contigs.fa <(zcat OSD2014-combined_workable.SR.fastq.gz) > OSD2014-combined-assembly.se.sam
 bwa mem -M -t 16 OSD-combined-assembly-contigs.fa <(zcat OSD2014-combined_workable.R1.fastq.gz) <(zcat OSD2014-combined_workable.R2.fastq.gz) > OSD2014-combined-assembly.se.sam
 ```
2. Index contigs

 ```bash
 samtools faidx OSD2014-combined-assembly-contigs.fa
 ```
2. Convert paired and single end SAM files to BAM and sort. We only keep mapped reads (**-F 4**) and with a mapquality of 10 (**-q 10**). Note: We use a fork from [samtools](https://github.com/dnanexus/samtools) to speed up the sorting.

 ```bash
 samtools view -@ 16 -q 10 -F 4 -bt OSD2014-combined-assembly-contigs.fa.fai OSD2014-combined-assembly.se.sam | samtools rocksort -@ 16 -m 3 - OSD2014-combined-assembly.se
 samtools view -@ 16 -q 10 -F 4 -bt OSD2014-combined-assembly-contigs.fa.fai OSD2014-combined-assembly.pe.sam |  samtools rocksort -@ 16 -m 3 - OSD2014-combined-assembly.pe
 ```
3. Merge BAM files. Note: Recommend to use [samtools](https://github.com/samtools/samtools/releases/tag/1.1) 0.1.19 or 1.1 for merging, newer versions of samtools has problems with files with a large amount of contigs.

 ```bash
 samtools merge -f -@ 16 OSD2014-combined-assembly.bam OSD2014-combined-assembly.pe.bam OSD2014-combined-assembly.se.bam
```
4. Sort and index the merged BAM file

 ```bash
 samtools rocksort -@ 16 -m 3 OSD2014-combined-assembly.bam OSD2014-combined-assembly.sorted
 samtools index OSD2014-combined-assembly.sorted.bam
```
5. Mark duplicates with [Picard](http://broadinstitute.github.io/picard/) tools.

 ```bash
 JAVA_OPT="-Xms2g -Xmx32g -XX:ParallelGCThreads=4 -XX:MaxPermSize=2g -XX:+CMSClassUnloadingEnabled"
 java ${JAVA_OPT} \
    -jar MarkDuplicates \
    INPUT=OSD2014-combined-assembly.sorted.bam \
    OUTPUT=OSD2014-combined-assembly.sorted.markdup.bam \ 
    METRICS_FILE=OSD2014-combined-assembly.sorted.markdup.metrics \ 
    AS=TRUE \
    VALIDATION_STRINGENCY=LENIENT \
    MAX_FILE_HANDLES_FOR_READ_ENDS_MAP=1000 \
    REMOVE_DUPLICATES=TRUE
 ```
6. Sort, index and get some statistics from the resulting BAM file

 ```bash
 samtools rocksort -@ 16 -m 3 OSD2014-combined-assembly.sorted.markdup.bam OSD2014-combined-assembly.sorted.markdup.sorted
 samtools index OSD2014-combined-assembly.sorted.markdup.sorted.bam
 samtools flagstat OSD2014-combined-assembly.sorted.markdup.sorted.bam > OSD2014-combined-assembly.sorted.markdup.sorted.flagstat
 ```
7. Get mean coverage per contig with [Bedtools](https://github.com/arq5x/bedtools2) and a script from [Metassemble](https://github.com/inodb/metassemble/blob/master/scripts/validate/map/gen_contig_cov_per_bam_table.py)

 ```bash
 genomeCoverageBed -ibam OSD2014-combined-assembly.sorted.markdup.sorted.bam > OSD2014-combined-assembly.sorted.markdup.sorted.coverage
 python gen_contig_cov_per_bam_table.py --isbedfiles OSD2014-combined-assembly.fa OSD2014-combined-assembly.sorted.markdup.sorted.coverage > OSD2014-combined-assembly.sorted.markdup.sorted.coverage.percontig
 ```
8. Perform gene prediction with [Prodigal](https://github.com/hyattpd/prodigal/)

 ```bash
 prodigal -q -i OSD2014-combined-assembly.fa -a OSD2014-combined-assembly.aa.fasta -d OSD2014-combined-assembly.nt.fasta -p meta -o OSD2014-combined-assembly.gff -f gff
 ```
9. Convert gff output from Prodigal to bed format with [Bedops](https://github.com/bedops/bedops)
 ```bash
 gff2bed < OSD2014-combined-assembly.gff | sort --parallel=8 -k1,1 -k2,2n > OSD2014-combined-assembly.bed
 ```

10. Convert BAM file to bed format with [Bedtools](https://github.com/arq5x/bedtools2)

 ```bash
 bamToBed -i OSD2014-combined-assembly.sorted.markdup.sorted.bam | sort --parallel=8 -k1,1 -k2,2n > OSD2014-combined-assembly.sorted.markdup.sorted.bed
 ```
11. Count gene coverage using [Bedtools](https://github.com/arq5x/bedtools2)

 ```bash
 bedtools coverage -hist -sorted  -b OSD2014-combined-assembly.sorted.markdup.sorted.bed -a OSD2014-combined-assembly.bed > OSD2014-combined-assembly.coverage.hist
 ```

12. Calculate the mean coverage of each ORF with the following awk [script](https://gist.github.com/genomewalker/089690cc59795ae73125#file-get_orf_coverage_from_bam-coassembly-awk)

 ```bash
 mawk -f file-get_orf_coverage_from_bam-coassembly.awk OSD2014-combined-assembly.coverage.hist > OSD2014-combined-assembly.orf-coverage.txt
 ```


> **NOTE:** We filtered out all contigs with a mean coverage < 2.

Files available for download:
 - All results: [Link](https://zarafa.mpi-bremen.de/owncloud/public.php?service=files&t=f0e297f451b9944b32f4b2366c74cde3&path=/assemblies/coAssembly)
 - Contigs: [Link](https://zarafa.mpi-bremen.de/owncloud/public.php?service=files&t=f0e297f451b9944b32f4b2366c74cde3&download&path=/assemblies/coAssembly/osd2014-coassembly_idba-ud.contigs.fasta.gz)
 - ORFs nucleotide: [Link](https://zarafa.mpi-bremen.de/owncloud/public.php?service=files&t=f0e297f451b9944b32f4b2366c74cde3&download&path=/assemblies/coAssembly/osd2014-coassembly_idba-ud.orfs.nt.fasta.gz)
 - ORFs aminoacid: [Link](https://zarafa.mpi-bremen.de/owncloud/public.php?service=files&t=f0e297f451b9944b32f4b2366c74cde3&download&path=/assemblies/coAssembly/osd2014-coassembly_idba-ud.orfs.aa.fasta.gz)
 - ORF mean coverage: [Link](https://zarafa.mpi-bremen.de/owncloud/public.php?service=files&t=f0e297f451b9944b32f4b2366c74cde3&download&path=/assemblies/coAssembly/osd2014-coassembly_idba-ud.orfs.coverage.txt.gz)

 
## Individual assemblies
For the individual assemblies we used the [OSD non-merged workable dataset] (https://zarafa.mpi-bremen.de/owncloud/public.php?service=files&t=f0e297f451b9944b32f4b2366c74cde3&path=/datasets/workable/metagenomes/non-merged) for all OSD samples. We ran three different assemblers [IDBA-UD](http://bioinformatics.oxfordjournals.org/content/28/11/1420.full), [RAY](http://www.genomebiology.com/2012/13/12/R122) and [SPADES](http://online.liebertpub.com/doi/abs/10.1089/cmb.2012.0021). After analysing the results we chose the SPADES assembly.

> **TODO:** Add results page

SPADES command used:

```bash
spades.py -1 OSD1_R1_shotgun_workable.fastq.gz -2 OSD1_R2_shotgun_workable.fastq.gz -s OSD1_SR_shotgun_workable.fastq.gz -t 16 -o OSD1-spades --careful -m 100
```

After the assembly is done we performed the same steps as described for the [combined assembly](https://github.com/MicroB3-IS/osd-analysis/wiki/OSD-assemblies#combined-assemblies).

Files available for download:
 - All results: [Link](https://zarafa.mpi-bremen.de/owncloud/public.php?service=files&t=f0e297f451b9944b32f4b2366c74cde3&path=/assemblies/bySample)