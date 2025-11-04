# How it works

Three main steps:
1. Read mapping
2. Genotyping
3. Converting genotypes to multilocus sequence alignments

See these [slides](https://liveuclac-my.sharepoint.com/:b:/g/personal/zcbtfu5_ucl_ac_uk/ESEvWkyLhcJKr8W20rWcF7YBFqTvBBm0oM1CaMd1Lrgb5Q?e=5CRZNZ) for more detail.

# Dataset

The dataset contains six individuals from five species of _Anopheles_ mosquitoes in the Maculipennis group (subgenus _Anopheles_): 
- two individuals of _An. freeborni_, ([Henderson et al., 2023](https://doi.org/10.1093/g3journal/jkac284)),
- one individual from each of the other four species, _An. martinius_, _An. melanoon_, _An. persiensis_ and _An. artemievi_ ([Yurchenko et al., 2023](https://doi.org/10.1186/s12915-023-01538-w)).

The reference genome is _An. atroparvus_ EBRO strain, AatrE4 ([GCA_015501955.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_015501955.1/)) ([Lukyanchikova et al., 2022](https://doi.org/10.1038/s41467-022-29599-5)).

For the purpose of this tutorial, the raw sequencing reads (fastq) and reference genome have been downsized to the first 1 million bases of chromosome 2L, denoted c2Lp1M.


# Inputs

- short reads: `fastq/<sample_id>_{1,2}.fastq.gz`
- reference genome: `data/ref/`
  * sequence: `AatrE4c2Lp1M.fa`; `CM027234.1` is the name of chromosome 2L
  * annotation: `AatrE4c2Lp1M.gff`
  * repeats: `AatrE4c2Lp1M.repeat.bed`
  * ploidy file: `AatrE4c2Lp1M.ploidy.txt`
- sample information (sample id, sex, population label): `data/sample.txt` (space-delimited)
```
SRR15646844  F  freeborni
SRR15646845  F  freeborni
SRR20493030  F  martinius
SRR20493031  M  melanoon
SRR20493032  F  persiensis
SRR20493034  M  artemievi
```

- list of populations/species: `data/pop.txt`
```
freeborni
martinius
melanoon
persiensis
artemievi
```

- Optional: Information for grouping loci into blocks: `block_info.txt` containing two space-delimited columns: 1) number of loci per block and 2) minimum size of the last block. For example, `50 20` means blocks of size 50 loci, with the last block having at least 20 loci.
```
50  20
100 40
```

Total input file size is about 160M.


# Running the pipeline

1. Create a working directory, e.g.

```sh
mkdir multilocus
cd multilocus
```

2. Obtain data files and scripts:
```sh
wget https://github.com/ythaworn/multilocus/raw/refs/heads/main/data.tar.gz
wget https://github.com/ythaworn/multilocus/raw/refs/heads/main/script.tar.gz

tar xzf data.tar.gz
tar xzf script.tar.gz
rm data.tar.gz script.tar.gz

# genome sequencing data
mkdir -p data/fastq
for s in SRR15646844 SRR15646845 SRR20493030 SRR20493031 SRR20493032 SRR20493034; do
  wget "https://github.com/ythaworn/multilocus/raw/refs/heads/main/fastq/${s}_1.fastq.gz" -P data/fastq
  wget "https://github.com/ythaworn/multilocus/raw/refs/heads/main/fastq/${s}_2.fastq.gz" -P data/fastq
done
```

3. __Edit paths and parameters__ in `script/multilocus.sh`. Open this file in a text editor such as `vi` or `nano`. Look for the line `wd="PATH/to/working-directory"` and replace `PATH/to/working-directory` with the path to the working directory, for example, an output from `pwd`. Feel free to explore and change other parameters, such as the number of CPUs and filtering parameters like `minDP` for minimum read depth for genotype calls (needs to be an even number).

4. Run it!

```sh
script/multilocus.sh
```

This should take less than 10 minutes to finish. The output size is about 250M. 

Screen outputs from commands are redirected to `log.txt`. This is useful for checking when things go wrong.


# Outputs

All outputs are in `out`, which contains multiple directories.
- Final multilocus alignments are in the `output` directory. There is one file for each type of genomic regions (e.g. coding, intron, non-coding), each minimum read depth cutoff (minDP) and each scaffold/chromosome of the reference genome.

For example, all coding loci in scaffold CM027234.1 (the only one in this example; it's chromosome 2L) using minDP of 20 are in `out/output/multilocus/minDP20/AatrE4c2Lp1M.coding.100.1000000.2000_CM027234.1.txt`

If blocking option was selected (`makeblock=true`), with a list of block sizes specified in `data/block_info.txt`, there will be additional directories such as `multilocus_block50`, where loci are groups into blocks of 50 loci along the scaffold/chromosome.

- Other directories contain intermediate files which can be deleted if no longer needed.
  * Read mapping (step 1) generates `bam` and `depth`
  * Genotyping (step 2) generates `vcf`
  * `mask` contains read depth masks used during conversion of genotypes to sequences, using files in `depth` as inputs
  * `loci` contains individual loci for each population in `vcf` and `fasta` formats
  * `dset` contains combined data from all populations

Example output can be downloaded [here](https://liveuclac-my.sharepoint.com/:u:/g/personal/zcbtfu5_ucl_ac_uk/Edl8fs29AGREuCQldTUc4fABusw-KbS50Tf-yBHOqLWluw?e=dTxkVC).