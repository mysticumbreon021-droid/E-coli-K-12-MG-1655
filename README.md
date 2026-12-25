# Computational Genome Analysis of *Escherichia coli* K-12 MG1655

## Project overview

This bioinformatics portfolio project examines the reference genome of *Escherichia coli* K-12 MG1655 and organizes a targeted investigation of genes associated with antimicrobial response, biofilm formation, and quorum sensing. The work uses a reference genome and its annotation to identify and contextualize genes of interest.

## Objectives

- Record core genome properties, including sequence length, GC content, and annotated feature counts.
- Locate selected genes in the reference annotation and group them by biological theme.
- Use established genome and pathway resources to interpret gene functions.
- Document a reproducible command-line workflow and its limitations.

## Documentation

- [Introduction and objectives](docs/01-introduction-and-objectives.md)
- [Methodology](docs/02-methodology.md)
- [Results and observations](docs/03-results-and-observations.md)
- [Discussion and conclusion](docs/04-discussion-and-conclusion.md)
- [References](docs/05-references.md)

## Genome information

| Property | Value |
| --- | --- |
| Organism | *Escherichia coli* K-12 MG1655 |
| RefSeq assembly | GCF_000005845.2 |
| GenBank assembly | GCA_000005845.2 |
| Chromosome accession | NC_000913.3 |
| Genome length | 4,641,652 bp |
| GC content | 50.79% |
| Annotated genes | 4,506 |
| Protein-coding sequences (CDS) | 4,340 |

The assembly and sequence identifiers refer to the NCBI reference genome. Feature totals can vary with annotation release and counting rules; the counts above are the project-reported values.

## Tools and technologies

- Linux shell utilities for file handling and text searches
- NCBI Datasets CLI for obtaining the reference assembly and annotation
- `unzip` for extracting the downloaded archive
- `seqkit` for FASTA sequence statistics
- NCBI RefSeq GFF3 annotation for gene and CDS feature searches
- NCBI Gene and EcoCyc for gene and pathway context

## Linux commands used

The following commands illustrate the reference-data retrieval and inspection workflow. They assume the NCBI Datasets CLI and SeqKit are installed.

```bash
# Download the MG1655 reference sequence, GFF3 annotation, and proteins
datasets download genome accession GCF_000005845.2 \
  --include genome,gff3,protein \
  --filename ecoli-mg1655.zip

# Extract the archive and locate the downloaded files
unzip -q ecoli-mg1655.zip -d ecoli-mg1655
find ecoli-mg1655/ncbi_dataset/data -type f

# Inspect sequence length and GC content from the genomic FASTA
seqkit stats -a ecoli-mg1655/ncbi_dataset/data/GCF_000005845.2/GCF_000005845.2_ASM584v2_genomic.fna

# Search the annotation for genes of interest (review the feature and attributes)
grep -Ei 'rpsL|rsmG|aphA|cypA|yojI|cbrC|csgA|csgB|csgD|fimA|fimE|fimG|fimH|flu|bcsA|luxS|pfs|tqsA|lsrA|lsrB|lsrC|lsrD|lsrK|lsrR|lsrF|entA|entB|entC|entD|entE|entF|entH|entS' \
  ecoli-mg1655/ncbi_dataset/data/GCF_000005845.2/genomic.gff
```

The extracted directory or exact filenames may differ with Datasets CLI versions. Confirm paths with `find` before running commands. The `grep` search is a candidate-finding step, not a definitive annotation parser; inspect matching GFF3 attributes and verify gene identifiers against a curated database.

## Major investigations

### 1. Streptomycin-associated genes

- **`rpsL`** encodes ribosomal protein S12, a known target associated with streptomycin susceptibility and resistance.
- **`rsmG`** encodes a 16S rRNA methyltransferase associated with ribosome function and streptomycin response.

The report also notes **`aphA`** separately as an additional annotated gene with an acid phosphatase/phosphotransferase product.

The analysis identifies the annotated loci and reviews their documented roles. Presence in the genome does not establish a resistance phenotype.

### 2. Antimicrobial-related genes

- **`cypA`**, **`yojI`**, and **`cbrC`** are included as genes of interest for antimicrobial-related annotation review.
- **Enterobactin pathway genes** are examined as a group, including biosynthesis and transport-associated loci (for example, `ent` genes where present in the reference annotation).

The pathway review distinguishes genes involved in iron acquisition from genes that directly determine antimicrobial susceptibility. Gene names and aliases should be checked against the selected annotation release and curated pathway records.

### 3. Biofilm-associated genes

- Curli-related genes: **`csgA`**, **`csgB`**, and **`csgD`**
- Type 1 fimbriae genes: **`fimA`**, **`fimE`**, **`fimG`**, and **`fimH`**
- Additional surface/biofilm-associated loci: **`flu`** and **`bcsA`**

The investigation considers the roles of curli, fimbriae, autotransporter Ag43 (`flu`), and cellulose synthesis (`bcsA`) in surface-associated behavior. Their presence indicates genomic potential, not expression or biofilm production under any specific condition.

### 4. Quorum-sensing genes

The LuxS/AI-2 and Lsr system genes reviewed are **`luxS`**, **`tqsA`**, **`lsrA`**, **`lsrB`**, **`lsrC`**, **`lsrD`**, **`lsrK`**, **`lsrR`**, and **`lsrF`**. The analysis uses annotation and pathway references to summarize their reported roles in AI-2 production, transport, processing, or regulation.

No exact annotation match for **`pfs`** was found in the screening; this search result does not establish that the gene is absent.

## Key findings

The project-reported reference genome summary is **4,641,652 bp**, **50.79% GC**, **4,506 annotated genes**, and **4,340 CDS**. The targeted investigations cover the gene groups listed above; interpretation should be tied to the annotation and references rather than inferred from gene names alone.

## Methodology

1. Retrieve the *E. coli* K-12 MG1655 reference assembly and accompanying annotation from NCBI.
2. Inspect the genomic FASTA and calculate sequence-level statistics with SeqKit.
3. Search the GFF3 annotation for the specified loci and pathway gene candidates.
4. Verify identifiers, aliases, and functional descriptions using NCBI Gene and EcoCyc.
5. Group findings by investigation theme and distinguish reference-genome annotation from experimentally measured phenotype.

For a reproducible analysis, record the download date, assembly accession/version, annotation release, tool versions, and the exact feature-counting rules used.

## Limitations

- This is a reference-genome analysis; it does not measure gene expression, protein abundance, mutation status in a separate isolate, or experimental phenotype.
- Annotation names and gene aliases can differ between releases. Text searches can miss aliases or return incidental matches, so candidate hits require manual or programmatic verification.
- Functional associations are drawn from existing annotations and literature and do not establish causation in this strain or under a particular condition.
- Antimicrobial response, biofilm formation, and quorum-sensing activity depend on genetic background and environmental conditions; sequence presence alone is insufficient to predict them.
- The summary metrics are project-reported and should be recalculated against the pinned assembly and annotation for strict reproducibility.

## References

1. NCBI RefSeq, *Escherichia coli* str. K-12 substr. MG1655 complete genome, **NC_000913.3**: <https://www.ncbi.nlm.nih.gov/nuccore/NC_000913.3>
2. NCBI Assembly, *Escherichia coli* K-12 MG1655, **GCA_000005845.2 / GCF_000005845.2**: <https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000005845.2/>
3. Keseler IM, et al. EcoCyc: fusing model organism databases with systems biology. *Nucleic Acids Research*. 2011;39(Database issue):D583–D590. <https://doi.org/10.1093/nar/gkq1143>
4. Surette MG, Miller MB, Bassler BL. Quorum sensing in *Escherichia coli*, *Salmonella typhimurium*, and *Vibrio harveyi*: a new family of genes responsible for autoinducer production. *Proceedings of the National Academy of Sciences*. 1999;96(4):1639–1644. <https://doi.org/10.1073/pnas.96.4.1639>
5. Raymond KN, Dertz EA, Kim SS. Enterobactin: an archetype for microbial iron transport. *Proceedings of the National Academy of Sciences*. 2003;100(7):3584–3588. <https://doi.org/10.1073/pnas.0630018100>
