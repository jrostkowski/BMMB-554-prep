# Week 3: How do two S. aureus isolates differ?

The mutant strain differs from the wildtype at 14 spots: 9 single-letter swaps (SNPs), 4 deletions, and 1 spot where two letters changed together (MNP). Most probably don't matter. A synonymous change like `p.Gly13Gly` in *yycJ* swaps a DNA letter, but the protein comes out the same. A missense change like `p.Lys3Met` in *spa* swaps one amino acid for another, which may or may not affect how the protein works.

The one that stands out is in *mecR1*. A single T->A turned codon 18 from TGT (cysteine) into TGA (stop), so the protein gets cut off at 17 of its 585 amino acids. MecR1 is the sensor that switches on *mecA*, the methicillin resistance gene, so this strain might not be able to turn resistance on. The catch is that many MRSA strains already have a broken MecI, which leaves *mecA* stuck on anyway. A lab test would settle it.

I trust this call because all ~20 reads at that spot showed the A. The one-off mismatches elsewhere were sequencing errors.

---

## How I did it

- **Data:** uploaded the mutant reads (`mutant_R1.fastq`, `mutant_R2.fastq`) and the wildtype reference (`wildtype.fna`, `.gbk`, `.gff`) to Galaxy
- **Snippy:** mapped the reads to the reference, called variants, and predicted their effect on genes
- **Reading the SNP table:**
  - `POS`: genome position
  - `TYPE`: kind of change (snp, del, mnp)
  - `REF` / `ALT`: wildtype vs mutant letters
  - `EVIDENCE`: read counts behind each letter
  - `EFFECT`: DNA change (`c.`) and protein change (`p.`)
  - `GENE` / `PRODUCT`: gene hit and the protein it normally makes
- **JBrowse:** checked the *mecR1* variant at position 47299. The gene is on the forward strand, and the correct reading frame was the second forward row, where TGT becomes TGA.

**Tutorial:** [GTN Microbial Variant Calling](https://training.galaxyproject.org/training-material/topics/variant-analysis/tutorials/microbial-variants/tutorial.html)
