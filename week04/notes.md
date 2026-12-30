# Week 4: What does a SNP actually do to a protein?

I used the Snippy variant table from the Galaxy Microbial Variant Calling tutorial (S. aureus) and checked three variants by hand and in Python.

- **Synonymous (yycJ, Gly13Gly):** GGT → GGG. The codon changed, but both code for glycine, so the protein doesn't change. This works because 64 codons code for only 20 amino acids.
- **Missense (WILD_00125, Trp373Cys):** TGG → TGC. Tryptophan has only one codon, so any change swaps the amino acid.
- **Stop gained (mecR1, Cys18*):** TGT → TGA. I confirmed in Python that the protein now stops after 17 of its 585 amino acids.

All three changes were in the 3rd letter of a codon, and only one was silent.

**mecR1:** MecR1 senses beta-lactam antibiotics and gets the MecI blocker removed so mecA (PBP2a) turns on. Without a working MecR1, mecA may never switch on, so the tutorial predicts lost resistance. But that's a prediction from sequence alone, and many MRSA strains have a broken mecR1 and stay resistant. A cefoxitin susceptibility test would settle it.