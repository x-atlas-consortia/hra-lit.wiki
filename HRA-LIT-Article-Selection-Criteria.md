A major goals of this project is to formalize the selection criteria used to identify scholarly articles relevant the Human Reference Atlas (HRA) project from a local copy of the [PubMed](https://pubmed.ncbi.nlm.nih.gov/). Data for select articles will be processed for incorporation into the HRA Lit (v0.6.0) knowledge graph, building on the work of Yongxin Kong's [HRA Lit (v0.5) dataset](https://github.com/cns-iu/hra-literature).

#### Broad Criteria
The HRA Lit knowledge graph all PubMed scholarly articles that are:
* indexed between Jan 1, 2014 and April 30, 2024.
* are associated with a MeSH Descriptor associated with 34 organ, tissue, or cell included in the Human Reference Atlas.

#### Identifying MeSH Descriptors
The HRA Lit knowledge graph leverages the [MeSH RDF Graph](https://id.nlm.nih.gov/mesh/query) to query the MeSH Heading Tree, which represents subject headings the complex tree hierarchy as an RDF graph. MeSH descriptors are organized in a [hierarchical tree](https://meshb.nlm.nih.gov/treeView) across 13 major biomedical subject areas (e.g., anatomy, organisms, diseases, and chemicals and drugs). 



### SPARQL Query
* [HRA-Lit MeSH Anatomy Descriptors (RQ)](https://github.com/x-atlas-consortia/hra-lit/blob/sql-datamodeling/queries/ad-hoc/mesh_anatomy_set.rq)
* [HRA-Lit MeSH Method Descriptors (RQ)](https://github.com/x-atlas-consortia/hra-lit/blob/sql-datamodeling/queries/ad-hoc/mesh_anatomy_set.rq)

### Data
* [HRA-Lit MeSH Anatomy Descriptors (CSV)](https://github.com/x-atlas-consortia/hra-lit/blob/sql-datamodeling/output-data/v0.6.0/reports/ad-hoc/mesh_anatomy_set_v0.2.csv)
* [HRA-Lit MeSH Methods Descriptors (CSV)](https://github.com/x-atlas-consortia/hra-lit/blob/sql-datamodeling/output-data/v0.6.0/reports/ad-hoc/mesh_method_set_v0.2.csv)
