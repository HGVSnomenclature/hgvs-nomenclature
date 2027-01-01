## Community Consultation

### Proposal SVD-WG013 (repeats)

<!-- !!! note "Status: open" -->
<!-- !!! warning "Status: decision pending" -->
<!-- !!! failure "Status: rejected" -->
!!! note "Status: open"

    Proposal SVD-WG013 opened for Community Consultation on December 7th, 2026,
    closing on February 28th, 2027.  
    Please vote for the proposal and provide feedback on the associated
    [GitHub discussion](https://github.com/HGVSnomenclature/hgvs-nomenclature/discussions/291).
<!-- Since [no major objections were
[received](https://github.com/HGVSnomenclature/hgvs-nomenclature/discussions/291),
the SVD-WG decided to **accept** the proposal. -->

In this proposal, we establish the procedures used to interpret two formats for
describing repeats, and we choose which of these formats should be used in
future descriptions.


#### Background

There are currently two
[formats](https://hgvs-nomenclature.org/recommendations/DNA/repeated) for
describing simple repeats: the unique repeat format and the mixed repeat
format. The proposal suggest to make the mixed repeat format mandatory.

In the
[widely used](https://www.ncbi.nlm.nih.gov/clinvar/search/?assembly=GRCh38&terms=Microsatellite)
unique repeat format, the leftmost coordinate of a repeat is given, followed by
the repeat unit and the number of occurrences. E.g., in reference sequence
`GATATG`, an expansion from two to five units of the `AT` repeat is described
as `2AT[5]`. In order to apply such a description, the following procedure is
followed:

##### Procedure 1

1. Use the given coordinate and repeat unit to calculate the rightmost
  coordinate of the repeat.
2. Remove the repeat from the reference sequence using the given coordinate and
  the calculated one.
3. Insert the repeat given in the description.

In the mixed repeat format, a range is given defining the extent of the repeat
sequence, followed by one or more repeat units and their number of occurrences.
E.g., `2_5AT[5]` describes a repeat expansion in `GATATG`, while
`2_5AT[5]CT[3]` adds three additional `CT` repeat units. Such a description is
applied as follows:

##### Procedure 2

1. Remove the repeat(s) from the reference sequence using the given range.
2. Insert the repeat(s) given in the description.


#### Proposal

Only the mixed repeat format contains all information required to allow variant
interpretation, e.g., we can determine the size of the reference and inserted
repeat and whether or not the repeat length is divisible by three. We propose
that only the mixed repeat format should be used, but acknowledge that the
unique repeat format is so widely used that a properly defined interpretation
is necessary.

1. The unique repeat format is interpreted as given in Procedure 1.
2. The mixed repeat format is interpreted as given in Procedure 2.
3. Simple repeats are described using the mixed repeat format. The unique
  repeat format should be deprecated.
