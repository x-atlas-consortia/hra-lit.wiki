Author: [Michael Ginda](https://github.com/mginda)

Last Edited: 2024-05-09

## Inclusion Criteria for Scientific Literature

A major goal of this project is to fine-tune the selection criteria used to identify publications that can provide scholarly evidence for the correctness of the Digital Object entities and relations covered in the Human Reference Atlas (HRA) from a local copy of [PubMed](https://pubmed.ncbi.nlm.nih.gov/)., see prior work at (cite) and the [HRAlit (v0.5) database](https://github.com/cns-iu/hra-literature) that uses the 5th release (v1.4) of the HRA. Selected publications will be incorporated into the HRAlit (v0.6) knowledge graph, which uses the 7th release of the HRA-KG. 

The HRAlit knowledge graph will incorporate data related to:
1. All PubMed scholarly articles that are:
    * published between January 1, 2010 and April 30, 2024.
    * indexed with a MeSH descriptor associated with any of the 31 organs, anatomical structures, tissues, or cell types included in the Human Reference Atlas.
2. Scholarly works produced and referenced by the HRA collaborators.
    * this will include all scholarly articles and books published and cited by the HRA project.

### Identifying MeSH Descriptors

#### Anatomical Structures Set
The HRAlit knowledge graph leverages the [MeSH RDF Graph](https://id.nlm.nih.gov/mesh/query) to query the MeSH Heading Tree, which represents subject headings the complex tree hierarchy as an RDF graph. MeSH descriptors are organized in a [hierarchical tree](https://meshb.nlm.nih.gov/treeView) across 13 major biomedical subject areas (e.g., anatomy, organisms, diseases, and chemicals and drugs).

Team members reviewed the MeSH descriptors from the Anatomy branch to identify subject headings related to the 34 organs and tissues incorporated in the HRA. After discussion [with EQ, BH, MG], the team decided the best course of action is to use system level subject headings (e.g., nervous system or respiratory system) to identify relevant children descriptors for organs, anatomical structures, tissues and cell types found in the HRA.

##### Anatomical Systems
* Musculoskeletal System, which includes the knee joint, spine, & patella
* Digestive System, which includes the liver, small intestine, large intestine, esophagus, & pancreas.
* Respiratory System, which includes the lung, bronchi, trachea, & larynx.
* Urogenital System, which includes the kidney, bladder, ureter, uterus, fallopian tubes & prostate.
* Cardiovascular System, which includes the heart, & blood vasculature
* Nervous System, which includes the brain, spinal cord, & nervous cells.
* Hemic and Immune Systems, which includes bone marrow, lymph nodes, palatine tonsil, blood & immune system cells

Some anatomical systems and group-level MeSH descriptors were not included in the SPARQL query: Endocrine System, Integumentary System, Stomatognathic System, Sense Organs, Embryonic Structures; however, some of their child descriptors are included based on the inclusion of special cases.

##### Special Cases
* Eye
* Skin
* Breast
* Placenta
* Adrenal Gland
* Adipose

Relevant subject heading descriptor were added to a SPARQL UNION query. Each UNION statement leverages the tree structure of MeSH RDF graph to select identifiers data for each identified MeSH descriptor and its children nodes. There are currently 1,103 MeSH descriptors associated with human anatomical structures associated with the HRAlit v0.6.0 knowledge graph, which can be reviewed in the linked data set. 

#### Analysis Methodologies Set
A secondary set of MeSH descriptors was also collected to identify all scholarly articles associated with selected analytic methods used by research teams associated with the HRA. Some of the identified analysis methods include: single cell analysis, proteomics, and RNA-sequencing. There are currently 9 methodology MeSH descriptors identified in this query, which can be reviewed in the linked data set.

### SPARQL Query
* [HRAlit MeSH Anatomy Descriptors (RQ)](https://github.com/x-atlas-consortia/hra-lit/blob/sql-datamodeling/queries/ad-hoc/mesh_anatomy_set.rq)
* [HRAlit MeSH Method Descriptors (RQ)](https://github.com/x-atlas-consortia/hra-lit/blob/sql-datamodeling/queries/ad-hoc/mesh_anatomy_set.rq)

### MeSH Descriptors Data
* [HRAlit MeSH Anatomy Descriptors (CSV)](https://github.com/x-atlas-consortia/hra-lit/blob/sql-datamodeling/output-data/v0.6.0/reports/ad-hoc/mesh_anatomy_set_v0.2.csv)
* [HRA-Lit MeSH Methods Descriptors (CSV)](https://github.com/x-atlas-consortia/hra-lit/blob/sql-datamodeling/output-data/v0.6.0/reports/ad-hoc/mesh_method_set_v0.2.csv)

***
## Impact on MeSH Descriptors on HRAlit Knowledge Graph Article Set

### Articles Identified by Anatomy Descriptors

| Dates     | Articles (#) |
|-----------|--------------|
| 2010-2024 |    2,198,334 |
| 2014-2024 |    1,667,880 |

### Articles Identified by Inner Join of Anatomy & Methods Descriptors

| Dates     | Articles (#) |
|-----------|--------------|
| 2010-2024 |       22,189 |
| 2014-2024 |       18,958 |
