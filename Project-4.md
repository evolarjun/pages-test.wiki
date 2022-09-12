# Project 4: Selection analysis on 293-aa blaKPC genes

## Background

BlaKPC is an important resistance gene to carbapenemases which are a family of beta-lactamases that are usually used as the last-line of defense to highly resistant organisms.  
The most common blaKPC allele is blaKPC-2, which is a 293 amino acid protein that we find in about 17,000 isolates in the Pathogen Detection system.
Insertions near the Omega loop are known to affect substrate binding and phenotype, but to our knowledge publications have not come out investigating positive selection on amino-acid substitutions in blaKPC.
Here we look at all the 293-aa blaKPC genes in MicroBIGG-E to see if we can find sites under positive selection in this enzyme.


## Step 1: Get a list of contigs with sequences of interest

### Step 1a: Create a working directory for this project

```shell
mkdir -p ~/project4
cd ~/project4
```

### Step 1b: Use BigQuery to get a list of contigs with KPC genes

```shell
bq query --use_legacy_sql=false --max_rows 50000 '
SELECT contig_acc, contig_url, start_on_contig, end_on_contig, strand, element_symbol
FROM `ncbi-pathogen-detect.pdbrowser.microbigge`
WHERE element_symbol LIKE "blaKPC%"
AND element_length = 293
AND amr_method IN ("EXACTX", "EXACTP", "ALLELEX", "ALLELEP", "BLASTX", "BLASTP")
' > 293aa_kpc_contigs.out
```

Lets take a look at the results

```shell
head 293aa_kpc_contigs.out
```

```
+----------------------+----------------------------------------------------------------------------------------------+-----------------+---------------+--------+----------------+
|      contig_acc      |                                          contig_url                                          | start_on_contig | end_on_contig | strand | element_symbol |
+----------------------+----------------------------------------------------------------------------------------------+-----------------+---------------+--------+----------------+
| DAGJCA010000251.1    | gs://ncbi-pathogen-assemblies/Klebsiella/858/709/DAGJCA010000251.1.fna.gz                    |             152 |          1033 | +      | blaKPC         |
| DAGFMJ010000187.1    | gs://ncbi-pathogen-assemblies/Klebsiella/874/735/DAGFMJ010000187.1.fna.gz                    |             308 |          1189 | +      | blaKPC         |
| DAGAHK010000102.1    | gs://ncbi-pathogen-assemblies/Klebsiella/1019/705/DAGAHK010000102.1.fna.gz                   |           10658 |         11539 | +      | blaKPC         |
| DAFWJT010000348.1    | gs://ncbi-pathogen-assemblies/Klebsiella/1141/057/DAFWJT010000348.1.fna.gz                   |             165 |          1046 | +      | blaKPC         |
| DAJACB010000057.1    | gs://ncbi-pathogen-assemblies/Escherichia_coli_Shigella/1386/299/DAJACB010000057.1.fna.gz    |            7204 |          8085 | +      | blaKPC-3       |
| NZ_KL407350.1        | gs://ncbi-pathogen-assemblies/Klebsiella/33/733/NZ_KL407350.1.fna.gz                         |           26561 |         27442 | +      | blaKPC-3       |
| NZ_LAKK01000012.1    | gs://ncbi-pathogen-assemblies/Klebsiella/66/427/NZ_LAKK01000012.1.fna.gz                     |         3087593 |       3088474 | +      | blaKPC-3       |
```

We'll use the fact that the `contig_acc` matches the filename in the contig_url in [Step 3](#step-3-cut-out-coding-sequences) below.

### Step 1c: How many contigs are we looking at?

```shell
wc -l 293aa_kpc_contigs.out
```

```
25849 293aa_kpc_contigs.out
```

Number of lines minus the header and footer 
25,849 - 4 = 25,845 contigs

It's a large number so we have to worry a little about performance. Note that for much larger numbers other approaches such as Google Cloud Dataproc or Kubernetes clusters can be used to perform the following steps in parallel.

## Step 2: Copy contig sequences from Google Storage bucket

### Step 2a: Download a subset of the sequences

In the interests of exercise time we'll just grab 10% of the contigs using the `head -n 250` to select the first 250. To get all 25,845 you would remove `| head -250` from the commandline.

```shell
mkdir contigs
# copy the contig sequences from GS bucket
time fgrep 'gs://' 293aa_kpc_contigs.out | awk '{print $4}' | head -n 250 | gsutil -m cp -I contigs
```

This should take a few tens of seconds, but if you remove the `shuf -n 250` to get all 25,800 it should take about 25 minutes. For even larger numbers of contigs an approach using [Cloud Dataproc](https://cloud.google.com/dataproc/), [Google Batch](https://cloud.google.com/batch/), or [Kubernetes](https://cloud.google.com/kubernetes-engine/) clusters could speed things up.

```
...
| [25.8k/25.8k files][329.7 MiB/329.8 MiB]  99% Done 108.2 KiB/s ETA 00:00:01
real		23m16.870s
user		7m57.187s
sys		1m15.007s
```

### Step 2b: 

To save time we've already performed the above step and put it into the bucket `gs://pd-asm-ngs-2022`. The commands below will copy the tarball from that google storage bucket and untar the files

```shell
gsutil cp gs://pd-asm-ngs-2022/project4/contigs.tar .
tar xf contigs.tar
```

Double check that you got all 25778 files
```shell
ls contigs | wc -l
```
```
25778
```

## Step 3: Cut out coding sequences

### Step 3a: Reformat FASTA contig identifiers and combine to one file

Here we change the FASTA identifiers to match the `contig_acc` field in the results of the query instead of the complex FASTA identifiers used by NCBI FASTA files. This will facilitate downstream processing. Remember in [Step 1b](#step-1b-use-bigquery-to-get-a-list-of-contigs-with-kpc-genes) we noticed that contig names match the filenames. We'll use that fact below.

```shell
time for file in contigs/*
do
    contig=`basename $file .fna.gz`
    zcat $file | sed "s/^>.*/>$contig/"
done > contigs.fna
```
```
real		1m43.022s
user		1m27.560s
sys		0m48.109s
```

### Step 3b: Create BED file of coordinates we want to cut out

[BED files](https://en.wikipedia.org/wiki/BED_(file_format)) are in the tab-delimited format <contig> <start> <stop> <score> <orientation>, so we're converting our SQL output to that format. Note that the BED files use the "half-open zero-based" coordinate system popularized by the [UCSC genome browsers](https://genome.ucsc.edu/) so we need to get the coordinates in that format by subtracting 1 from the start coordinate.

```shell
fgrep 'gs://' 293aa_kpc_contigs.out | awk '{print $2"\t"$6-1"\t"$8"\t"$12"\t1\t"$10}' > kpc_cds.bed
```

### Step 3c: Cut out coding sequence

```shell
time cat contigs.fna | seqkit subseq --bed kpc_cds.bed > kpc_cds_all.fna
```

```
[INFO] read BED file ...
[INFO] 25845 BED features loaded

real		0m0.923s
user		0m0.495s
sys		0m0.559s
```

## Step 4: Prepare sequences for selection analysis


Trim stop codon and remove duplicate sequences for FUBAR analysis, then rename sequences to format suitable for downstream analysis

```shell
\cat kpc_cds_all.fna \
    | seqkit subseq -r 1:879 \
    | seqkit rmdup -s -D kpc.duplicate_list \
    | perl -pe 's/>(.*)_.*(blaKPC.*)/>$2_$1/' \
    > kpc_cds.fna
```

How many unique CDS sequences do we have from the starting 25,162?

```shell
fgrep -c '>' kpc_cds.fna
```

```
141
```

## Step 5: Use RAxML to infer a tree

Note that all sequences are closely related and the same length so we will treat the FASTA file as an alignment. We need a tree to perform the FUBAR selection test below with HyPhy.

```shell
raxml-ng --search --msa-format FASTA --msa kpc_cds.fna --model GTR+I+G --redo
```

### Step 6: Run FUBAR test with HyPhy

We're going to use [HyPhy](http://hyphy.org/) to perform the [FUBAR](http://www.hyphy.org/w/index.php/FUBAR) (Fast, Unconstrained Bayesian AppRoximation for Inferring Selection) test of [Murrell et al. 2013](http://dx.doi.org/10.1093/molbev/mst030). In addition to running from the command-line as seen below there is a web server for HyPhy at <https://datamonkey.org> and a [GUI interface](http://hyphy.org) to run HyPhy on your own machine. 

__Need some additional background on FUBAR test__


```shell
hyphy fubar --alignment kpc_cds.fna --tree kpc_cds.fna.raxml.bestTree | tee kpc_cds.fubar
```

```
...
### Running an iterative zeroth order variational Bayes procedure to estimate the posterior mean of rate weights
* Using the following settings
	* Dirichlet alpha  : 0.5

### Tabulating site-level results
|     Codon      |   Partition    |     alpha      |      beta      |Posterior prob for positive selection|
|:--------------:|:--------------:|:--------------:|:--------------:|:-----------------------------------:|
|      212       |       1        |        0.708   |        6.537   |       Pos. posterior = 0.9126       |
|      239       |       1        |        1.100   |        7.172   |       Pos. posterior = 0.9228       |
----
## FUBAR inferred 2 sites subject to diversifying positive selection at posterior probability >= 0.9
Of these,  0.16 are expected to be false positives (95% confidence interval of 0-1 )

```

For a more expansive and prettier view of the results of the FUBAR tests you can upload the `kpc_cds.fna.FUBAR.json` created by our run of `hyphy` to <http://vision.hyphy.org/FUBAR>. There are, of course, other tests you might also try such as the Fixed Effects Likelihood test (FEL) e.g.:

```shell
hyphy fel --alignment kpc_cds.fna --tree kpc_cds.fna.raxml.bestTree | tee kpc_cds.fel
```

## Discussion

[Galdadas et al. 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6110804/) investigates the structure of blaKPC-2 blaKPC-2 and look at important residues, we see that position 239 occurs immediately next to the conserved disulfide bond position 238 and is close to the binding pocket.  

We ran this analysis with all 25,000 contigs containing 293-aa blaKPC genes and the slowest step is grabbing and copying the sequences from the google storage bucket which took about 22 minutes for 25,000 sequences. If we wanted to do something similar with a larger set of contigs, say those that contain blaTEM genes (~193,000 contigs) you might want to use a Kubernetes cluster or Google Cloud Dataproc to extract the coding sequences in parallel and deduplicate them. 
