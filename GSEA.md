# Activity Name

## Objective
## Time Estimate
* Estimated Time Required: 1hr
* Actual Time Required: 2hr
* Start Date: Apr 11th
* Finish Date:Apr 11th

## To-Do
Explain the reasons for using each of the above parameters.
What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
What is its pvalue, ES, NES and FDR associated with it.
How many genes in its leading edge?
What is the top gene associated with this geneset.

## Progress
* Just copy-pasted the text into empty text files with appropriate names.
* Imported into GSEA with no errors.
<img width="897" alt="Screenshot 2023-04-12 at 12 05 22 AM" src="https://user-images.githubusercontent.com/67123247/231346599-6b01ce71-de75-48f2-b06d-9e3347e1979c.png">
* Couldn't find the 'gene set permutation' option.


## Solutions

1. These filters help remove uninteresting and or uninformative terms that may be significantly enriched within our dataset. Since GO terms are (loosely) hierarchical, we will find many significant enrichments for large parent terms that aren't particularly specific. This can be useful depending on what question we'd like to answer with our analysis, but in this case we want low-level specifics. Important to note that there are no hard and fast rules here.

2. 

See below table for answers for Q2


NAME | GS<br> follow link to MSigDB | GS DETAILS | SIZE | ES | NES | NOM p-val | FDR q-val | FWER p-val | RANK AT MAX | LEADING EDGE
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --




MENSCHYMAL:

HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION | HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION | Details ... | 145 | 0.8635254 | 2.573211 | 0.0 | 0.0 | 0.0 | 1024 | tags=57%, list=7%, signal=60%
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --

leading edge length * percentage of gene hits = 145 * 0.57 = 82.65; so roughly 83 genes.


IMMUNOREACTIVE:

COLLAGEN FIBRIL ORGANIZATION%GOBP%GO:0030199 | COLLAGEN FIBRIL ORGANIZATION%GOBP%GO:0030199 | Details ... | 76 | 0.8839284 | 2.4307454 | 0.0 | 0.0 | 0.0 | 900 | tags=58%, list=6%, signal=61%
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --

leading edge length * percentage of gene hits = 76 * 0.58 = 44.08; so roughly 44 genes in leading edge.





## Refs

Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A. G., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005b). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences of the United States of America, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102