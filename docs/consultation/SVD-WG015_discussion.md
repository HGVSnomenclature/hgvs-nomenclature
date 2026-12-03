# Nomenclature of positions upstream and downstream of transcripts

## Introduction
In the meeting of 7-10-2024, the committee decided that positions upstream and
downstream of a transcript may be addressed using the `c.` and `n.` coordinate
systems as long as these positions are within the boundaries of the reference
sequence. A notable advantage of this is the ability to address promoter and
regulatory regions relative to the transcript they act upon. The committee did,
however, not decide on the syntax used to address these positions.

Below we see an overview of the `c.` coordinate system. The coordinates in red
denote the upstream and downstream positions. Please note that the exact syntax
is still under discussion.

![`c.` positions](SVD-WG015_discussion_image.svg)

## Considerations
The project leaders of the Variant Validator and Mutalyzer have discussed this
issue briefly and both agree that more clarification is needed before they can
proceed further. They have identified three candidates, a fourth was added
later:

**1**. Exonic numbering, i.e., relative to the start or end of the coding region.
  E.g., if the transcript starts at position `c.-100`, the first nucleotide
  upstream is addressed as `c.-101`. If the transcript ends at position
  `c.*100`, the first nucleotide downstream is addressed as `c.*101`.  
  Likewise, for non-coding transcripts, the first nucleotide upstream is
  addressed as `n.-1`. If a non-coding transcript ends at position `n.100`,
  the first nucleotide downstream is addressed as `n.101`.

**2**. Intronic numbering, i.e., relative to the start or end of the transcript.
  E.g., if the transcript starts at position `c.-100`, the first nucleotide
  upstream is addressed as `c.-100-1`. If the transcript ends at position
  `c.*100`, the first nucleotide downstream is addressed as `c.*100+1`.  
  Likewise, for non-coding transcripts, the first nucleotide upstream is
  addressed as `n.1-1`. If a non-coding transcript ends at position `n.100`,
  the first nucleotide downstream is addressed as `n.100+1`.

**3**. Intronic numbering with additional annotation. This idea was
  [proposed](https://hgvs-nomenclature.org/stable/consultation/open-issues/#numbering-gene-flanking-nucleotides)
  with the intention to easily tell intronic and intergenic regions apart.
  E.g., if the transcript starts at position `c.-100`, the first nucleotide
  upstream is addressed as `c.-100-u1`. If the transcript ends at position
  `c.*100`, the first nucleotide downstream is addressed as `c.*100+d1`.  
  Likewise, for non-coding transcripts, the first nucleotide upstream is
  addressed as `n.1-u1`. If a non-coding transcript ends at position `n.100`,
  the first nucleotide downstream is addressed as `n.100+d1`.  
  Alternatively, the `u` and `d` could be replaced with one letter (an `i` for
  "intergenic" for example) because the `+` and `-` already indicate whether a
  position is upstream or downstream.

**4**. Pure upstream and downstream numbering. E.g., the first nucleotide upstream
  is addressed as `c.u1`, the first nucleotide downstream is addressed as
  `c.d1`.  
  Likewise, for non-coding transcripts, the first nucleotide upstream is
  addressed as `n.u1`, the first nucleotide downstream is addressed as
  `n.d1`.

Note that with options **3** and **4**, intergenic positions can be
distinghuished from exonic and intronic ones. Option **1** makes no
distinction between exons an intergenic regions, while option **2** makes no
distinction between introns and intergenic regions.

Some examples of the different options are given below. Potential
interpretation difficulties are highlighted in bold.
 
| Description (`c.` coordinates)                                    | 1          | 2             | 3a         | 3b         | 4
|:--                                                                |:--         |:--            |:--         |:--         |:-- 
| 10 nucleotides before the transcription start site.               | **`-110`** | **`-100-10`** | `-100-u10` | `-100-i10` | `u10`
| 10 nucleotides after the transcription start site.                | **`-90`**  | `-90`         | `-90`      | `-90`      | `-90`
| 10 nucleotides before the end of an intron in the 5' UTR.         | `-50-10`   | **`-50-10`**  | `-50-10`   | `-50-10`   | `-50-10`
| 10 nucleotides after the start of an intron in the coding region. | `50+10`    | `50+10`       | `50+10`    | `50+10`    | `50+10`
| 10 nucleotides after the start of an intron in the 3' UTR.        | `*50+10`   | **`*50+10`**  | `*50+10`   | `*50+10`   | `*50+10`
| 10 nucleotides before the transcription end                       | **`*90`**  | `*90`         | `*90`      | `*90`      | `*90`
| 10 nucleotides after the transcription end                        | **`*110`** | **`*100+10`** | `*100+d10` | `*100+i10` | `d10`

| Description (`n.` coordinates)                                    | 1          | 2             | 3a         | 3b         | 4
|:--                                                                |:--         |:--            |:--         |:--         |:-- 
| 10 nucleotides before the transcription start site.               | `-10`      | `1-10`        | `1-u10`    | `1-i10`    | `u10`
| 10 nucleotides after the transcription start site.                | `10`       | `10`          | `10`       | `10`       | `10`
| 10 nucleotides after the start of an intron.                      | `50+10`    | **`50+10`**   | `50+10`    | `50+10`    | `50+10`
| 10 nucleotides before the transcription end                       | **`90`**   | `90`          | `90`       | `90`       | `90`
| 10 nucleotides after the transcription end                        | **`110`**  | **`100+10`**  | `100+d10`  | `100+i10`  | `d10`

Currently, the Variant Validator has no support for any of these options and
Mutalyzer supports option 1. Both project leaders endorse options 2 and 3 and
strongly advise against option 1. The project leader of Mutalyzer has expressed
a preference for option 3a and is open for options 3b and 4.
