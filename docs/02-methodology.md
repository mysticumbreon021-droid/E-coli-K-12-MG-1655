# Methodology

## 1. Genome data retrieval

The *Escherichia coli* K-12 MG1655 reference genome was obtained from NCBI. The selected RefSeq assembly is **GCF_000005845.2**, and the chromosome sequence is **NC_000913.3**. The analysis used the corresponding nucleotide sequence in FASTA format, the feature annotation in GFF3 format, and the GenBank file containing sequence and annotation information.

## 2. Linux environment and command-line workflow

Genome exploration was performed in **Ubuntu through Windows Subsystem for Linux (WSL)**. The report lists the following commands as part of the command-line workflow:

- `pwd`, `ls`, `mkdir`, and `cd` for checking the working directory, listing files, creating a directory, and navigating between directories.
- `head` for viewing the beginning of a file.
- `grep` for searching annotation text for terms of interest.
- `tr` for transforming text.
- `wc` for counting lines or characters.
- `sort` and `uniq` for sorting text and identifying unique entries.
- `cut` for selecting fields from delimited text.
- `awk` for processing text fields and performing calculations.

These commands were used to explore the downloaded sequence and annotation files. The specific command arguments and any scripts are not specified here.

## 3. Genome length and nucleotide composition

The FASTA file was used as the source for genome-length and nucleotide-composition analysis. Genome length was determined from the nucleotide sequence, and the occurrences of adenine (A), thymine (T), guanine (G), and cytosine (C) were considered to characterize the sequence composition. The resulting summary was recorded as the total genome length and base composition.

## 4. GC content calculation

GC content was calculated from the nucleotide sequence by dividing the combined number of guanine and cytosine bases by the total number of A, T, G, and C bases, then multiplying by 100:

**GC (%) = [(G + C) / (A + T + G + C)] × 100**

Here, *A*, *T*, *G*, and *C* denote the respective nucleotide counts in the analyzed reference sequence.

## 5. Genome annotation analysis

The GFF3 file was examined to review annotated genomic features, including genes, coding DNA sequences (CDS), tRNA, rRNA, and other elements. Annotation entries were considered alongside their associated feature information.

The GenBank file was used to inspect gene annotations, locus tags, genomic coordinates, and predicted product descriptions. Using both annotation formats supported review of the feature records and their reported descriptions.

## 6. Gene-screening investigations

Annotation files were screened for genes associated with the four project themes:

1. **Streptomycin-associated ribosomal functions:** **rpsL** and **rsmG** were examined in relation to ribosomal function and streptomycin-associated resistance mechanisms.
2. **Antimicrobial compound-related pathways:** the screening covered **cypA**, **yojI**, and **cbrC**, as well as genes associated with colicin and microcin functions and enterobactin biosynthesis and transport.
3. **Biofilm-associated genes:** the screening covered **csgA**, **csgB**, **csgD**, **fimA**, **fimE**, **fimG**, **fimH**, **flu** (antigen 43), and **bcsA**, representing the reported focus on curli fibres, fimbriae, cell aggregation, and cellulose biosynthesis.
4. **LuxS/AI-2 quorum-sensing genes:** the screening covered **luxS**, **tqsA**, **lsrA**, **lsrB**, **lsrC**, **lsrD**, **lsrK**, **lsrR**, and **lsrF**, including the Lsr-mediated signal uptake and processing system.

The screening identified annotation records for review; it did not involve experimental assays of gene expression, antimicrobial activity, biofilm formation, or quorum-sensing activity.

## 7. Recording and interpretation

For each feature of interest, annotation information was reviewed and recorded with relevant identifiers and descriptions, including locus tags, genomic coordinates, and predicted products where available. The identified genomic features were then related to their established biological functions through relevant scientific literature. Interpretations were based on the reference sequence and its annotations and were not treated as experimental findings.
