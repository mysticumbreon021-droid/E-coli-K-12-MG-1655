# 1. Discussion

## A. Genome Characterization

The *Escherichia coli* K-12 MG1655 reference chromosome analyzed in this project is assembly **GCF_000005845.2** and accession **NC_000913.3**. Its reported length is **4,641,652 bp**, with a GC content of **50.79%**. The genome is described as circular, double-stranded DNA. The nucleotide counts recorded for A, T, G, and C sum to the reported genome length and provide the basis for the GC-content calculation.

The annotation summary includes **4,506 genes** and **4,340 CDS**, as well as **216 exons**, **50 mobile genetic elements**, **108 ncRNA**, **1 origin of replication**, **145 pseudogenes**, **22 rRNA**, **1 region**, **48 sequence features**, and **86 tRNA**. Together, these annotations provide a structured view of the reference genome and support targeted searches for genes of interest. Feature counts describe the annotation and its classification; they do not by themselves indicate gene activity or biological phenotype.

## B. Streptomycin-Associated Genes

The **rpsL** gene encodes ribosomal protein S12, a component of the small ribosomal subunit and a known target associated with streptomycin action. Changes in this target can be relevant to streptomycin resistance, which makes **rpsL** an appropriate locus for a genome-based investigation. **rsmG** encodes a methyltransferase involved in modification of 16S rRNA and is therefore associated with ribosome function and streptomycin response. These established roles provide biological context for screening the two genes; the project did not analyze their sequence for mutations or test antimicrobial susceptibility.

The report also separately records **aphA** with an annotated acid phosphatase/phosphotransferase product. This is an annotation observation and is not evidence that the project demonstrated antibiotic resistance.

## C. Antimicrobial Compound-Related Genes

The screened genes represent distinct functions related to antimicrobial compounds. **cypA** is annotated as a colicin V production-associated protein, **yojI** as a microcin J25 export-associated transporter, and **cbrC** as a colicin E2 tolerance-associated protein. These annotations distinguish production-associated functions, export, and tolerance; they do not establish that the compounds were produced, exported, or active in an experimental condition.

The **entA**, **entB**, **entC**, **entD**, **entE**, **entF**, **entH**, and **entS** genes were included as enterobactin pathway genes. Enterobactin is associated with iron acquisition, and the pathway includes biosynthesis and transport functions. This iron-acquisition role is distinct from colicin production, microcin export, and colicin tolerance.

## D. Biofilm-Associated Genes

The screened biofilm-associated genes represent several types of surface structures and processes. **csgA**, **csgB**, and **csgD** are associated in the report with curli; curli fibres are extracellular structures linked to surface-associated growth and biofilm formation. **fimA**, **fimE**, **fimG**, and **fimH** are associated with type I fimbriae, which contribute to bacterial attachment. **flu**, also known as antigen 43, is associated with cell aggregation. **bcsA** is associated with cellulose biosynthesis, which contributes to the extracellular matrix of some biofilms.

These functional associations explain why the genes were included in the investigation. Their presence or annotation does not demonstrate expression, production of the corresponding structures, or biofilm formation by the reference strain under any particular condition.

## E. Quorum Sensing

The LuxS/AI-2 system is a bacterial signaling pathway in which LuxS is associated with production of the AI-2 signal. The screened Lsr system genes—**lsrA**, **lsrB**, **lsrC**, **lsrD**, **lsrK**, **lsrR**, and **lsrF**—are associated with signal uptake, processing, and regulation. **tqsA** was also reported as present in the screening. The annotation search reported no exact match for **pfs**; this is a search result and does not establish that the gene is absent.

The project identifies these loci for pathway-level review, but does not measure AI-2, gene expression, signal uptake, or quorum-sensing activity. Accordingly, the pathway roles provide biological context rather than experimentally validated activity in this analysis.

# 2. Conclusion

This project explored the *E. coli* K-12 MG1655 reference genome using Linux command-line tools in Ubuntu through WSL. It examined sequence length and nucleotide composition, calculated GC content from the FASTA sequence, and reviewed genomic features and annotations using GFF3 and GenBank files.

The annotation-based investigations covered four biological themes: streptomycin-associated ribosomal genes; antimicrobial compound-related genes and enterobactin; biofilm-associated structures and processes; and LuxS/AI-2 and Lsr quorum sensing. The work also provided practical experience with command-line bioinformatics, including navigating files and reviewing sequence and annotation data. The results describe reference-genome sequence and annotation observations and do not establish experimental phenotypes.

# 3. Limitations

- The investigation was based on reference-genome sequence and annotation rather than experimental validation.
- No experimental gene-expression analysis was performed.
- No antibiotic susceptibility testing was performed.
- No comprehensive mutation analysis was performed.
- No experimental biofilm-formation or quorum-sensing validation was performed.

# 4. Future Scope

Future work could compare the MG1655 genome with other *E. coli* strains using comparative genomics, conduct sequence-based mutation analysis, and experimentally validate selected gene-expression, antimicrobial-susceptibility, biofilm, or quorum-sensing observations.
