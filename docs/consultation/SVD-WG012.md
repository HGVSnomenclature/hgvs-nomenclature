## Community Consultation

### Proposal SVD-WG012 (nucleotides)

<!-- !!! note "Status: open" -->
<!-- !!! warning "Status: decision pending" -->
<!-- !!! failure "Status: rejected" -->
!!! note "Status: open"

    Proposal SVD-WG012 opened for Community Consultation on December 7th, 2026,
    closing on February 28th, 2027.  
    Please vote for the proposal and provide feedback on the associated
    [GitHub discussion](https://github.com/HGVSnomenclature/hgvs-nomenclature/discussions/290).
<!-- Since [no major objections were
[received](https://github.com/HGVSnomenclature/hgvs-nomenclature/discussions/290),
the SVD-WG decided to **accept** the proposal. -->

The proposal suggests correcting the errors on the Standards page of the HGVS
[Nomenclature recommendations](https://hgvs-nomenclature.org/background/standards/).


#### Background

For specifying the description of nucleotides (DNA/RNA), the page refers to the
[Nomenclature for Incompletely Specified Bases in Nucleic Acid Sequences](https://iubmb.qmul.ac.uk/misc/naseq.html).
However, at multiple places in the HGVS Nomenclature pages, IUPAC codes are
used. These codes (notably the `U` for uracil) have become mainstream in RNA
descriptions. Since the page refers to an existing standard at the time the
HGVS Nomenclature standard was established, but uses a mix of two related
standards, this proposal suggests to follow both standards to correct the
issue.


#### Proposal

- Add a reference to [IUPAC-NAABB](https://iupac.qmul.ac.uk/misc/naabb.html).
- Use uppercase letters for RNA sequences to adhere to the IUPAC standard.

As a consequence, `U` and other frequently used nucleotides like `I` can be
used to describe variants on RNA level, while retaining the ability to use
ambiguous codes.
