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
