Welcome to the cortar wiki!

The `cortar` package is an R tool developed to quantifying changes in pre-mRNA splicing from RNA-seq BAM files. It identifies various aberrant splicing events including exon-skipping, intron-retention, and cryptic splice-site use in test samples and compares relative splicing frequency to controls. 

`cortar` provides detailed output including human-readable excel reports, and graphical representation of changes in relative splicing event frequency.

Currently, `cortar` supports three modes, each with different use cases: `default`, `panel`, and `research`.
* Default: cortar takes multiple RNA-seq samples each with a candidate gene and generates reports of changes in splicing the candidate gene for each sample, using the remaining samples (as long as they not listed with the same candidate gene) as controls.
* Panel: similar to default except a list of genes is provided and reports are generated for each sample and gene combination.
* Research: using multiple RNA-seq samples and a single gene, this mode uses the variation across samples to graphically display patterns of canonical splicing across the gene of interest.