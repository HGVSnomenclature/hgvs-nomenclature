## Community Consultation

### Proposal SVD-WG014 (combining variants)

<!-- !!! note "Status: open" -->
<!-- !!! warning "Status: decision pending" -->
<!-- !!! failure "Status: rejected" -->
!!! note "Status: draft"

> Proposal SVD-WG014 opened for Community Consultation on ???, closing on ???.  
> Please vote for the proposal and provide feedback on the associated
> [GitHub discussion](https://github.com/HGVSnomenclature/hgvs-nomenclature/discussions/???).
<!-- > Since [no major objections were
[received](https://github.com/HGVSnomenclature/hgvs-nomenclature/discussions/???),
the SVD-WG decided to **accept** the proposal. -->

In this proposal, we give a practical recommendation for describing
combinations of variants (allele descriptions) and how to obtain effect
predictions from tools that do not support these types of descriptions.


#### Background

Since SVD-WG010 was primarily motivated to prevent errors resulting from effect
prediction of nearby variants (especially those within one codon), we propose
to address this effect prediction problem directly. We argue that this problem
is the result of shortcomings in current effect predictors, which will be
solved as these effect predictors evolve. Indeed, there are implementations
available that have no such shortcomings. As a temporary workaround, we propose
to use non-standard descriptions when needed.


#### Proposal

We propose to remove the following note, including its exception, on the
[delins](https://hgvs-nomenclature.org/stable/recommendations/DNA/delins) page:

> Two variants separated by one or more nucleotides should be described
> individually and not as a "delins".

On the [general](https://hgvs-nomenclature.org/stable/recommendations/general/)
page, we would like to replace the line

> Descriptions on RNA/protein level should describe the changes observed on
> that level (RNA/protein) and not try to incorporate any knowledge regarding
> the change on DNA-level (see Discussion below).

with

> Descriptions on RNA/protein level should describe the changes observed or
> predicted on that level (RNA/protein) and not try to incorporate any
> knowledge regarding the change on DNA-level (see Discussion below).

Finally, we propose to add the following paragraph to the
[general](https://hgvs-nomenclature.org/stable/recommendations/general/)
recommendations and to refer to this paragraph from the appropriate pages
(e.g., the substitution
[notes](https://hgvs-nomenclature.org/stable/recommendations/DNA/substitution/#notes)).

> The presence of more than one variant may change the predicted impact at the
> protein level. Therefore, the best way to achieve an accurate protein
> description is to consider the full allele description.
> 
> Examples:
> 
> - When considered separately, `NM_002001.4:c.31C>A` and `NM_002001.4:c.33G>A`
>   lead to predictions `p.(Leu11Met)` and `p.(=)` respectively. However,
>   considering the two variants together as `NM_002001.4:c.[31C>A;33G>A]`
>   results in the alternate missense `p.(Leu11Ile)`.
> - `NM_002001.4:c.5del` and `NM_002001.4:c.8_9del` both lead to a prediction
>   of a frameshift. The combined allele `NM_002001.4:c.[5del;8_9del]` results
>   in prediction of the delins `p.(Ala2_Pro3delinsVal)`.
> 
> In general, it is preferred to describe multiple variants together using the
> allele syntax as shown above (for details, see the relevant "Alleles" pages
> in other sections), rather than as a delins. However, it is also acceptable
> to merge non-adjacent variants if that form is more suitable for the data.
> Additionally, some tools (e.g., those to predict a protein effect) are unable
> to handle allele descriptions. In these cases, alleles MAY be described as
> one large delins as a workaround.
> 
> Examples:
> 
> - `NM_002001.4:c.[31C>A;33G>A]` may be expressed as
>   `NM_002001.4:c.31_33delinsATA`.
> - `NM_002001.4:c.[5del;8_9del]` may be expressed as
>   `NM_002001.4:g.424_428delinsTC`.
> 
> For written reports and database submissions, the allele syntax SHOULD be
> used.
