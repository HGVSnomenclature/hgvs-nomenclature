## Community Consultation

### Proposal SVD-WG015 (up- and downstream positions)

<!-- !!! note "Status: open" -->
<!-- !!! warning "Status: decision pending" -->
<!-- !!! failure "Status: rejected" -->
!!! note "Status: draft"

> Proposal SVD-WG015 opened for Community Consultation on ???, closing on ???.  
> Please vote for the proposal and provide feedback on the associated
> [GitHub discussion](https://github.com/HGVSnomenclature/hgvs-nomenclature/discussions/???).
<!-- Since [no major objections were
[received](https://github.com/HGVSnomenclature/hgvs-nomenclature/discussions/???),
the SVD-WG decided to **accept** the proposal. -->

In this proposal, we propose new syntax to describe positions relative to the
transcription start and end site respectively.


#### Background

The HVNC proposes that positions upstream of a transcription start
site/downstream of the polyA-addition site may be addressed using the `c.` and
`n.` coordinate systems as long as these positions are within the genomic
reference sequence used (e.g., `NC_000001.11`). An advantage of this is the
ability to deduce a possible effect of the variant described on the promoter
and regulatory regions relative to the transcript they act upon.


#### Proposal

We use `u` for upstream positions and `d` for downstream positions. E.g., for
coding DNA transcripts, the first nucleotide upstream of the transcript start
site is addressed as `c.u1` and the first nucleotide downstream of the
polyA-addition site is addressed as `c.d1`. Likewise, for non-coding
transcripts, the first nucleotide upstream is addressed as `n.u1`, the first
nucleotide downstream is addressed as `n.d1`. We therefore propose to replace
the text under the heading "transcript flanking" in the
[coding DNA numbering](https://hgvs-nomenclature.org/stable/background/numbering/#coding-dna-reference-sequences)
section with the following:

> Variants in nucleotides beyond the boundaries of a transcript, but within the
> boundaries of the genomic reference sequence used may be described using
> upstream (`u`) or downstream (`d`) positions relative to the annotated
> transcription start or end respectively.
> 
> Examples:
> 
> - `c.u10` denotes the position 10 nucleotides upstream of the annotated
>   reference transcript.
> - `c.d10` denotes the position 10 nucleotides downstream of the annotated
>   reference transcript.

Likewise, we propose to replace the text under the third bullet in the
[non-coding DNA numbering](https://hgvs-nomenclature.org/stable/background/numbering/#non-coding-dna-reference-sequences)
sections with the following:

> Nucleotides beyond the boundaries of a transcript, but within the boundaries
> of the genomic reference sequence used, are numbered as for coding DNA
> reference sequences (see above), but proceeded by `n.` (instead of `c.`).

Additionally, we propose to modify the
[figure](https://hgvs-nomenclature.org/stable/background/numbering/#figure) in
which the different numbering systems are explained to reflect the changes
proposed above.

Finally, we propose to update the examples to reflect the changes proposed
above.

- [Deletions extending beyond the transcribed region](https://hgvs-nomenclature.org/stable/recommendations/DNA/deletion/#examples):
  Change the negative examples into positive ones.

> Genomic deletions extending 5' of a transcript can additionally be described
> like `NC_000023.11(NM_004006.2):c.(u?_-244)_(31+1_32-1)del` (`c.-244` is the
> first nucleotide of `NM_004006.2`). Deletions extending 3' of a transcript
> can be described like
> `NC_000023.11(NM_004006.2):c.(10086+1_10087-1)_(*2691_d?)del` (`c.*2691` is
> the last nucleotide of `NM_004006.2`).

- [Deletions of genes](https://hgvs-nomenclature.org/stable/recommendations/DNA/deletion/#examples):
  Add a gene deletion example.

> `NC_000023.11(NM_004006.2):c.u1000_d1000del`: a deletion of the entire DMD
> gene, where the deletion starts 1000 nucleotides before the transcription
> start site and ends 1000 nucleotides after the end of the transcript.

- [Duplications extending beyond the transcribed region](https://hgvs-nomenclature.org/stable/recommendations/DNA/duplication/#examples):
  Change the negative examples into positive ones.

> Genomic duplications extending 5' of a transcript can additionally be
> described like `NC_000023.11(NM_004006.2):c.(u?_-244)_(31+1_32-1)dup`
> (`c.-244` is the first nucleotide of `NM_004006.2`). Duplications extending
> 3' of a transcript can be described like
> `NC_000023.11(NM_004006.2):c.(10086+1_10087-1)_(*2691_d?)dup` (`c.*2691` is
> the last nucleotide of `NM_004006.2`).

- [Duplication of genes](https://hgvs-nomenclature.org/stable/recommendations/DNA/duplication/#examples):
  Add a gene duplication example.

> `NC_000023.11(NM_004006.2):c.u1000_d1000dup`: a duplication of the entire DMD
> gene, including 1000 upstream and downstream nucleotides.

- [Duplication of genes](https://hgvs-nomenclature.org/stable/recommendations/DNA/duplication/#examples):
  Remove the line:

> Describing the duplication based on a coding DNA reference sequence using
> `NC_000023.11(NM_004006.2):c.(-205839_-62966)_(*21568_*61692)dup` makes no
> sense."

- [How should I describe a variant in the promoter region of a gene?](https://hgvs-nomenclature.org/stable/recommendations/DNA/substitution/#discussion)
  Change the (already positive) example.

> [...] However, when using a genomic reference sequence, this variant can be
> described as `NC_000023.10(NM_000109.4):c.u278C>T`. [...]
