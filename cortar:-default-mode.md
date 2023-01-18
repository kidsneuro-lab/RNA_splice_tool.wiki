# Default Mode

`cortar` default mode is used to quantify changes in relative frequency of splicing events in a single gene.

It takes multiple RNA-seq BAM files as input, listed as either a control or a test sample and outputs a report for each test sample.

It achieves this by first noting the candidate genes listed next to all of the test samples. Next, it computes the frequency of splicing events across each intron in the chosen genes for each of the BAM files. The relative frequency of each event is averaged across all BAM files except for the test samples associated with that gene. Then the difference of the averaged control relative frequency and the test file relative frequency is computed for each test sample, giving the change in relative splicing.  

The input for default mode is a sample file, a text file containing:


The default mode generates a report of relative splicing event frequency for each BAM file. The output is an excel file which contains:


Here is an example of how to use the default mode with the `samplefile.tsv` described above:

```

```
