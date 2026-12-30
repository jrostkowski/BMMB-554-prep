# BMMB 554 Prep

I will be taking BMMB 554 (Bioinformatics I) in Spring 2027. I'm using this repo to learn the basics before the class starts, using real genome data and Python.

Each week I pick one question, work through it in a notebook, and write short notes on what I found. The running example is *Staphylococcus aureus* and MRSA, the antibiotic-resistant version of it.

## Weeks

| Week | Question | What I did |
|---|---|---|
| [week01](week01) | What does a bacterial genome look like? | Downloaded the MRSA (USA300) genome and the mecA gene from NCBI, calculated GC content, and found where mecA sits on the chromosome |
| [week02](week02) | Why is MRSA resistant to methicillin? | Translated mecA into its protein (PBP2a) and checked that a non-resistant strain (NCTC 8325) doesn't have the gene |
| [week03](week03) | How do two *S. aureus* isolates differ? | Ran Snippy in Galaxy to compare a mutant strain's reads to a reference genome, found 14 variants, and checked the most interesting one (a stop codon in mecR1) in JBrowse |
| [week04](week04) | What does a SNP actually do to a protein? | Counted variant effects with pandas, worked out a synonymous, a missense and a stop-gained change by hand, then proved the mecR1 stop codon from the raw DNA in Python |

## Tools

- **Python and Jupyter notebooks:** my own functions for reading FASTA files, reverse complements and translation, plus pandas for variant tables
- **Galaxy:** Snippy for variant calling and JBrowse for looking at reads
- **NCBI:** for genomes and gene sequences
