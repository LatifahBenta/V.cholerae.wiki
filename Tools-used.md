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

# Define input/output files
input_dir="/home/administrator/projects/v.cholerae"
output_dir="/home/administrator/projects/v.cholerae/virulence_screening_results"
database="vfdb"

# Create the output directory if it doesn't exist
mkdir -p $output_dir

# Initialize array to store tab filenames
tab_files=()

# Loop through input files in the directory

for input_file in $input_dir/*.fna; do
    # Extract file name without extension
    filename=$(basename -- "$input_file")
    filename_no_ext="${filename%.*}"

    # Run Abricate
    abricate --db $database $input_file > "$output_dir/$filename_no_ext.results.csv"

    # Store tab filename for combining results step
    tab_files+=("$output_dir/$filename_no_ext.results.csv")

    # Display completion message
    echo "Virulence genes screening completed for $filename"
done

# Combine results and save to a CSV file
abricate --summary "${tab_files[@]}" > "$output_dir/combined_results.csv"


echo "All files processed. Results saved in $output_dir"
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
You can view these tree in the results folder under *Phylogenetics*. 

## 4. Multilocus Sequence Typing (MLST).
An unambiguous procedure for characterizing isolates of bacterial species using the sequences of internal fragments of usually seven house-keeping genes.

This is a command-line tool.

### Installation.

`conda install -c conda-forge -c bioconda -c default mlst`

### Usage.

This is the script we used to run our sequences 

```
#!/bin/bash

#Output file
output_file="Pilot_mlst.csv"
#Header for CSV file
echo "Sequences, ST, Allele Profiles" > "output_file"

for i in *.fna
do
mlst $i >> $output_file
done
```
The results for this is found in the results folder under **Strain typing**

 

