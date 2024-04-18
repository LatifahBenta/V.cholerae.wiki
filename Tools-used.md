In this section, we present the tools utilized in the project along with the installation procedures. Additionally, we highlight encountered errors during the installation process.

## 1. ABRicate
- Its a tool used for Mass screening of contigs for antimicrobial resistance or virulence genes.
- Here we used ABRicate to screen for virulence genes against The virulence Finder Database. (VFDB)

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
    abricate --db vfdb "$file" >> AMR__resfinder.tab
done
```




## 2. pubMLST
pubMLST is a website that hosts a collection of open-access, curated  databases, for characterising isolates with typing schemes.

For our pilot run we used pubMLST for strain typing.

### How to use pubMLST for straintyping

pubMLST is highly interactive and easy to use.

1. On your browser, type in pubMLST

2. On the Homepage select the organisms tab

3. Choose *V. cholerae* as your organism of choice

4. You can drag and drop your sequences or copy and paste them.

5. Then submit your sequence

The sequences that we strain typed are found on the homepage of this repository. For the pilot run we used ten sequences.

## 3.Parsnp.

Parsnp is a commandline tool used for microbial core genome alignment and Single Nucleotide Polymorphism (SNP) detection.

### Installation.

After creating an environment for parsnp, you can install it by running the following code

`conda install -Bioconda parsnp`

### Usage

Use the following script to run parsnp

```
!/bin/bash

# Define paths and variables
INPUT_DIR="/home/administrator/Documents/V.cholerae/Pilotseq"
OUTPUT_DIR="/home/administrator/Documents/V.cholerae/parsnp"
REF_SEQ="/home/administrator/Documents/V.cholerae/REFSEQ/GCA_001292745.1/GCA_001292745.1_V._cholerae_116-17b_genomic.fna"
THREADS=4

# Step 1: Run parsnp to align genomes
parsnp -r "$REF_SEQ" -d "$INPUT_DIR" -o "$OUTPUT_DIR" -p "$THREADS"

# Check if parsnp was successful and output file exists
if [ -f "$OUTPUT_DIR/parsnp.xmfa" ]; then
    # Step 2: Generate SNP matrix
    harvesttools -i "$OUTPUT_DIR/parsnp.xmfa" -v -c

    # Check if harvesttools was successful and output file exists
    if [ -f "$OUTPUT_DIR/core.snp" ]; then
        # Step 3: Construct phylogenetic tree
        fasttree -nt -gtr < "$OUTPUT_DIR/core.snp" > "$OUTPUT_DIR/tree.nwk"
    else
        echo "Error: core.snp file not found after running harvesttools."
    fi
else
 ```
Interactive Tree of Life (iTOL) was used to visualize the phylogenetic tree that was generated from this data.
 

