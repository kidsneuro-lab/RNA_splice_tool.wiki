# Default Mode

The `cortar` package's default mode is a tool for quantifying changes in the relative frequency of splicing events in a single gene. It takes multiple RNA-seq BAM files as input, where some are designated as control samples and others as test samples. The output is a report for each test sample, showing the change in relative splicing frequency compared to the control samples.

The process includes:
* Identifying the genes associated with the test samples
* Computing the frequency of splicing events across each intron in the chosen genes for each BAM file
* On a gene-by-gene basis, averaging the relative frequency of each event across all test/control BAM files not associated with that gene
* Calculating the difference between the averaged control relative frequency and the test file relative frequency for each test sample.

## Usage
The input for default mode is a samplefile, a tab-separated text file containing six columns and a row for each sample (as shown below):
* sampleID: A unique identifier for the sample (alphanumeric symbols and underscores only)
* familyID: A unique identifier for related samples that should be analyzed together
* sampletype: Whether analysis and report is desired for this sample ("test" or "")
* genes: Gene symbol for gene under investigation (can be blank for panel/research mode)
* transcript: Transcript under investigation (blank transcript will default to the canonical RefSeq transcript)
* bamfile: Absolute or relative file path to the processed bamfile of the sample

```
#> sampleID       familyID   sampletype   genes      transcript       bamfile
#> testsample_1   1	     test         NEU1       NM_000434        Z:/path/to/bamfile/proband_1.bam
#> testsample_2   2	     test         TTN	     NM_001267550     Z:/path/to/bamfile/proband_2.bam
#> testsample_3   3	     test         CFTR	     NM_000492	      Z:/path/to/bamfile/proband_3.bam
#> testsample_4   4	     test         NF1	     NM_001042492     Z:/path/to/bamfile/proband_4.bam
#> control_4      4		          NF1	     NM_001042492     Z:/path/to/bamfile/mother_4.bam
#> testsample_5   5	     test         COL2A1     NM_001844	      Z:/path/to/bamfile/proband_5.bam
```

Here is an example of how to use the default mode with the `samplefile.tsv` described above:

``` r
cortar(
  file = "path/to/samplefile.tsv",
  mode = "default",
  assembly = "hg38",
  annotation = "UCSC",
  paired = TRUE,
  stranded = 2,
  output_dir = "path/to/output/directory"
)
```
# Panel Mode

# Research Mode


# Output

## Excel Report
Default mode and panel mode both generate a report of relative splicing event frequency for each BAM file + gene combination. The report is an excel file which contains the following information:
* assembly: `hg38` or `hg19`
* proband: The sampleID for the sample
* seqnames: The chromosome name
* start: The start coordinate of the splice-junction
* end: The end coordinate of the splice-junction
* width: The size of the intron excised from the splicing reaction
* strand: The strand of the gene
* event: Description of the splicing event
* annotated: Whether the splicing event is in a high confidence (NM) annotated RefSeq transcript (either `canonical` isoform, or `alternative` isoform)
* frame_conserved: Whether the splicing event will maintain the same three nucleotide reading frame as the canonical transcript
* unique: Whether the splicing event is unique to the proband (1/1) or family
* difference: The relative change of the splicing event as a proportion of events across that intron compared to controls
* pct_testsample_1: The proportion of the given splicing event across its intron in the test sample
* controlavg: The proportion of the given splicing event across its intron, averaged across the controls
* controlsd: The variance in the controlavg
* controln: The number of controls used
* count_test-sample1: The raw read counts for the event in the test sample
* controlavgreads: The average read counts for the event in the controls
* two/three/four_sd: Whether the change in the splicing event is outside 2/3/4 standard deviations of the controls
* intron_no: The number denoting which intron of the transcript the splicing event is in
* SJ_IR: Whether the event is a splicing junction (SJ) or intron retention (IR)

For example:

|assembly|proband|seqnames|start|end|width|strand|gene|event|annotated|frame_conserved|unique|difference|pct_testsample_1|controlavg|controlsd|controln|count_testsample_1|controlavgreads|two_sd|three_sd|four_sd|intron_no|SJ_IR|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|
|hg38|testsample_1|chr6|31860622|31861195|574|-|NEU1|cryptic donor ~ exon 4| |FALSE| |72.21%|73.30%|1.09%|0.21%|3|464|17.66666667|TRUE|TRUE|TRUE|3|SJ|
|hg38|testsample_1|chr6|31860622|31861187|566|-|NEU1|canonical exon 3-4 splicing|canonical|TRUE| |-63.22%|22.43%|85.65%|2.16%|3|142|1365.666667|TRUE|TRUE|TRUE|3|SJ|
|hg38|testsample_1|chr6|31860622|31861187|566|-|NEU1|intron 3 retention|canonical| | |-8.76%|3.48%|12.24%|1.60%|3|22|198.6666667|TRUE|TRUE|TRUE|3|IR|
|hg38|testsample_1|chr6|31860179|31860438|260|-|NEU1|exon 4 ~ cryptic acceptor| |FALSE| |3.02%|10.17%|7.14%|2.40%|3|325|310|FALSE|FALSE|FALSE|4|SJ|
|hg38|testsample_1|chr6|31861451|31861998|548|-|NEU1|canonical exon 2-3 splicing|canonical|TRUE| |2.37%|82.92%|80.56%|1.78%|3|1702|2233.666667|FALSE|FALSE|FALSE|2|SJ|
|hg38|testsample_1|chr6|31861451|31861998|548|-|NEU1|intron 2 retention|canonical| | |-2.24%|16.59%|18.83%|1.75%|3|340.5|535.6666667|FALSE|FALSE|FALSE|2|IR|
|hg38|testsample_1|chr6|31860265|31860438|174|-|NEU1|canonical exon 4-5 splicing|canonical|TRUE| |-2.01%|71.38%|73.39%|2.83%|3|2282|3155|FALSE|FALSE|FALSE|4|SJ|
|hg38|testsample_1|chr6|31862192|31862617|426|-|NEU1|intron 1 retention|canonical| | |-1.38%|18.46%|19.84%|2.60%|3|420|525.8333333|FALSE|FALSE|FALSE|1|IR|
|hg38|testsample_1|chr6|31862192|31862617|426|-|NEU1|canonical exon 1-2 splicing|canonical|TRUE| |1.38%|81.54%|80.16%|2.60%|3|1855|2057.666667|FALSE|FALSE|FALSE|1|SJ|

## Splicing Visualisation

