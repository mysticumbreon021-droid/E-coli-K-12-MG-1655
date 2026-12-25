# Linux Command Workflow

This document separates command examples shown in the project README from suggested command forms. The README describes its commands as illustrative workflow examples, not as a confirmed execution log. The methodology also lists several Linux utilities but does not preserve their exact arguments or invocations.

## Commands documented in the README

### Retrieve the reference data

```bash
datasets download genome accession GCF_000005845.2 \
  --include genome,gff3,protein \
  --filename ecoli-mg1655.zip
```

Downloads the reference genome sequence, GFF3 annotation, and protein data using the NCBI Datasets CLI. No command output is recorded in the project documentation.

### Extract the downloaded files

```bash
unzip -q ecoli-mg1655.zip -d ecoli-mg1655
```

Extracts the downloaded archive into the `ecoli-mg1655` directory. No command output is recorded in the project documentation.

### List extracted files

```bash
find ecoli-mg1655/ncbi_dataset/data -type f
```

Lists files beneath the extracted NCBI dataset directory. The exact listing is not recorded.

### Inspect sequence length and GC content

```bash
seqkit stats -a ecoli-mg1655/ncbi_dataset/data/GCF_000005845.2/GCF_000005845.2_ASM584v2_genomic.fna
```

Requests sequence statistics, including length and GC content, for the genomic FASTA file. The project documentation reports a genome length of **4,641,652 bp** and GC content of **50.79%**; it does not preserve the command's exact output.

### Search the annotation for genes of interest

```bash
grep -Ei 'rpsL|rsmG|aphA|cypA|yojI|cbrC|csgA|csgB|csgD|fimA|fimE|fimG|fimH|flu|bcsA|luxS|pfs|tqsA|lsrA|lsrB|lsrC|lsrD|lsrK|lsrR|lsrF|entA|entB|entC|entD|entE|entF|entH|entS' \
  ecoli-mg1655/ncbi_dataset/data/GCF_000005845.2/genomic.gff
```

Searches the GFF annotation text for the listed gene names. The README cautions that this is candidate finding and that matching annotations should be reviewed; the exact search output is not recorded.

## Suggested command examples (not documented as executed)

The methodology lists `head`, `grep`, `wc`, and `awk` among the Linux utilities used, but does not specify their original arguments. The following are examples of how those listed utilities could be applied to inspect files and count GFF feature records; they are **suggestions, not confirmed executed commands**.

### Preview the start of the FASTA or GFF file

```bash
head -n 5 ecoli-mg1655/ncbi_dataset/data/GCF_000005845.2/GCF_000005845.2_ASM584v2_genomic.fna
```

Displays the first five lines of the FASTA file. The specific preview is not recorded.

```bash
head -n 5 ecoli-mg1655/ncbi_dataset/data/GCF_000005845.2/genomic.gff
```

Displays the first five lines of the GFF file. The specific preview is not recorded.

### Count feature records in the GFF file

```bash
grep -v '^#' ecoli-mg1655/ncbi_dataset/data/GCF_000005845.2/genomic.gff | wc -l
```

Counts non-comment lines in the GFF file. This is only a rough line count and may include non-feature records; it should not be treated as an authoritative feature count. Its output is not documented.

```bash
awk -F '\t' '$0 !~ /^#/ && NF == 9 {count[$3]++} END {for (type in count) print type, count[type]}' \
  ecoli-mg1655/ncbi_dataset/data/GCF_000005845.2/genomic.gff
```

Groups nine-field GFF feature rows by the feature-type field and counts each type. This is a suggested analysis example; the project documentation does not record this exact command or its output.

File paths and extracted filenames may vary by NCBI Datasets CLI version. The README recommends confirming paths with `find` before using them.
