In this section, we present the tools utilized in the project along with the installation procedures. Additionally, we highlight encountered errors during the installation process.

## 1. ABRicate
- Its a tool used for Mass screening of contigs for antimicrobial resistance or virulence genes.

### Installation:

`conda install -c conda-forge -c bioconda -c defaults abricate`

`abricate --check`

`abricate --list` 

### Usage
- To run ABRicate use the script;


```
#!/bin/bash

# Loop through files matching the pattern GCA_*_genomic.fna.gz
for file in GCA_*_genomic.fna.gz; do
    # Run abricate with the specified database on each file and append the output file
    abricate --db resfinder "$file" >> AMR__resfinder.tab
done
```




## 2. pubMLST
pubMLST is a website that hosts a collection of open-access, curated  databases, for characterising isolates with typing schemes.

For our pilot run we used pubMLST for strain typing.

# How to use pubMLST for straintyping

pubMLST is highly interactive and easy to use.

1. On your browser, type in pubMLST

2. On the Homepage select the organisms tab

3. Choose *V. cholerae* as your organism of choice

4. You can drag and drop your sequences or copy and paste them.

5. Then submit your sequence

The sequences that we strain typed are found on the homepage of this repository. For the pilot run we used ten sequences.

## Parsnp.

Parsnp is a commandline tool used for efficient microbial core genome alignment and Single Nucleotide Polymorphism (SNP) detection.

# Installation.

After creating an environment for parsnp, you can install it by running the following code

`conda install -Bioconda parsnp`

# Running parsnp

Use the following script to run parsnp

 

