# osu_miseq_2017

**Description**
osu_miseq_2017 is the project to pipeline the miseq 300 DNA barcoding data.


It includes scripts that wraps other programs to assist our data analysis. It consists of 3 major parts:
**1) Preprocessing reads**
This part runs:<br />
A) Fastqc on raw reads.
B) trimming with trimmomatic. 
C) fastqc on trimmed reads.
D) grouping trimmed reads according to their DNA barcode. 
E) Convert fastqc to fasta.
F) Combines all reads per sample.

**2) Usearch/Vsearch generating OTU table**

**3) Data base establishment and taxonomy assignment**

**4) Data analysis using phyloseq and metacoder**

