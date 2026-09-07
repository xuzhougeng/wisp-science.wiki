*English · [简体中文](Bioinformatics-Databases-zh)*

# Bioinformatics Databases (MCP)

v1.9.0 ships public biology/chemistry retrieval as an **in-process native catalog** (`mcp_bio`). It does not start a Python MCP subprocess, and there is no bundled ketcher server. **Settings → Connections** lists **23 featured connectors and 247 tools**, covering ~80 upstream databases. The sidebar Capabilities MCP count is the number of **enabled connectors**, not 23 independent servers.

The built-in agent discovers tools with `search_mcp_tools` and calls them with `use_mcp_tool`. **Do not guess tool names**; describe the database or the goal. The full schema is never copied into every model request.

Toggle connectors under **Settings → Connections**. Custom stdio / HTTP MCP (Notion, Parallel Search, plugin servers, …) uses **Add connection** on the same page and is separate from this catalog.

Reusable workflows live on **[Skills](Skills)**.

## How to use it

- Name the database or the goal, e.g. “Use only PubMed for plant single-cell transcriptomics and return PMIDs.”
- To disable a domain, turn it off in **Settings → Connections**, then start a new session or wait for an idle Agent rebuild.
- CLI: `WISP_MCP_PKG=mcp_pubmed` (or any `mcp_<domain>`) selects one domain; default `mcp_bio` selects every implemented domain. `WISP_MCP_COMMAND` **replaces** the bundled catalog.
- NCBI / OpenAlex contact fields and keys live in **Settings → Credentials** (OS keyring).
- Responses are almost always **bounded pages**, with totals, missing-id lists and source URLs. A page is not a full-database dump.

## Notices

- **KEGG** is for academic use of the KEGG website/API; non-academic use needs a commercial license from Pathway Solutions. The client queries `rest.kegg.jp` and does not redistribute the KEGG database.
- **CADD** is subject to the upstream API usage conditions.
- **PanglaoDB** queries a published marker-gene snapshot, not a live full database.
- **Sanger Cell Model Passports** tools carry an academic/non-commercial notice in their descriptions.
- **ZINC SmallWorld** uses the public ZINC20 for-sale index; that is not exhaustive ZINC22 coverage.
- **PubMed full text / copyright**: an open-access flag is **not** a reuse grant. The retired PMC OA Web Service is not called.
- Retrieval sends HTTPS to databases you explicitly query. Secrets never go into SQLite.

## 23 connectors

| Connector | Package | Tools | Upstream |
|---|---|---:|---|
| [BioMart](#biomart) | `mcp_biomart` | 8 | Ensembl BioMart, Ensembl usage terms |
| [bioRxiv](#biorxiv) | `mcp_biorxiv` | 7 | bioRxiv / medRxiv API |
| [Cancer Models](#cancer-models) | `mcp_cancer_models` | 11 | cBioPortal, Sanger Cell Model Passports |
| [CellGuide](#cellguide) | `mcp_cellguide` | 5 | CZ CELLxGENE CellGuide |
| [ChEMBL](#chembl) | `mcp_chembl` | 6 | ChEMBL web services |
| [Chemistry](#chemistry) | `mcp_chemistry` | 12 | PubChem, ChEBI, Rhea, BindingDB |
| [Clinical Genomics](#clinical-genomics) | `mcp_clinical_genomics` | 20 | CIViC, ClinGen, Open Targets |
| [Clinical Trials](#clinical-trials) | `mcp_clinical_trials` | 6 | ClinicalTrials.gov API |
| [Drug Regulatory](#drug-regulatory) | `mcp_drug_regulatory` | 7 | openFDA Drugs@FDA, openFDA drug labels |
| [Expression](#expression) | `mcp_expression` | 15 | GTEx, PanglaoDB |
| [Genes Ontologies](#genes-ontologies) | `mcp_genes_ontologies` | 10 | MyGene.info, UniProt, OLS, QuickGO, Reactome, KEGG API and usage conditions |
| [Genomes](#genomes) | `mcp_genomes` | 11 | Ensembl REST, UCSC Genome Browser API |
| [Human Genetics](#human-genetics) | `mcp_human_genetics` | 14 | GWAS Catalog, eQTL Catalogue, PheWeb |
| [Literature](#literature) | `mcp_literature` | 9 | OpenAlex, arXiv API, arXiv API usage terms |
| [Omics Archives](#omics-archives) | `mcp_omics_archives` | 17 | NCBI GEO, ArrayExpress, MetaboLights, MGnify, PRIDE |
| [Protein Annotation](#protein-annotation) | `mcp_protein_annotation` | 13 | InterPro, Human Protein Atlas, STRING |
| [PubMed](#pubmed) | `mcp_pubmed` | 7 | PubMed, NCBI E-utilities, Europe PMC |
| [Regulation](#regulation) | `mcp_regulation` | 16 | ENCODE, JASPAR, UniBind |
| [Research Resources](#research-resources) | `mcp_research_resources` | 5 | Antibody Registry, Grants.gov API |
| [RNA](#rna) | `mcp_rna` | 9 | Rfam API |
| [Structures Interactions](#structures-interactions) | `mcp_structures_interactions` | 16 | RCSB PDB, AlphaFold DB, EMDB, Complex Portal, IntAct |
| [Variants](#variants) | `mcp_variants` | 18 | CADD API and usage conditions, gnomAD, ClinVar, dbSNP |
| [ZINC](#zinc) | `mcp_zinc` | 5 | ZINC / CartBlanche22, SmallWorld API |

## Every tool, by domain

Tool names are the call identifiers. Descriptions come from the same Rust `catalog()` used at dispatch.

### BioMart

<a id="biomart"></a>

Query Ensembl BioMart for genomic annotations, identifier translation and cross-references. Discover marts, species datasets, attributes and filters before retrieving a bounded result table.

Sources: [Ensembl BioMart](https://www.ensembl.org/info/data/biomart/index.html), [Ensembl usage terms](https://www.ensembl.org/info/about/legal/disclaimer.html).

| Tool | What it does |
|---|---|
| `list_marts` | List Ensembl BioMart marts. |
| `list_datasets` | List datasets in one Ensembl BioMart mart. |
| `list_common_attributes` | List attributes on the Ensembl Genes Features page (attribute page feature_page) for a dataset. |
| `list_all_attributes` | List every BioMart attribute for a dataset. |
| `list_filters` | List BioMart filters for a dataset. |
| `get_data` | Query Ensembl BioMart for a bounded TSV table. |
| `get_translation` | Translate one identifier between BioMart attributes (for example hgnc_symbol → ensembl_gene_id) by querying the dataset with an ID-list filter, not a full-ta… |
| `batch_translate` | Translate up to 200 identifiers between BioMart attributes in one ID-list query (from_attr must be a filter). |

### bioRxiv

<a id="biorxiv"></a>

Find bioRxiv and medRxiv preprints, inspect manuscript versions and publication links, and retrieve category, funder and usage summaries.

Sources: [bioRxiv / medRxiv API](https://api.biorxiv.org/).

| Tool | What it does |
|---|---|
| `get_categories` | List the 27 bioRxiv subject categories accepted as the Content API category query parameter. |
| `get_content_statistics` | Retrieve platform-wide bioRxiv new and revised preprint counts from the Content API summary endpoint. |
| `get_preprint` | Retrieve every version of one bioRxiv or medRxiv preprint by DOI from the Content API. |
| `get_usage_statistics` | Retrieve abstract-view, full-text-view and PDF-download counts from the Content API usage endpoint. |
| `search_by_funder` | Page through preprints that declare a funder ROR identifier. |
| `search_preprints` | Page through bioRxiv or medRxiv preprint metadata. |
| `search_published_preprints` | Page through preprint-to-journal links from the Content API pubs endpoint, or from the bioRxiv-only publisher prefix endpoint. |

### Cancer Models

<a id="cancer-models"></a>

Explore cBioPortal cancer studies, molecular profiles, samples and clinical data, alongside Sanger Cell Model Passports for cancer models.

Sources: [cBioPortal](https://docs.cbioportal.org/web-API-and-Clients/), [Sanger Cell Model Passports](https://depmap.sanger.ac.uk/documentation/api/).

| Tool | What it does |
|---|---|
| `cbioportal_clinical_attributes` | Catalogue clinical attributes for one cBioPortal study (patient- or sample-level; STRING or NUMBER). |
| `cbioportal_cna_in_gene` | Discrete copy-number calls (GISTIC-style −2..2) for one gene in one cBioPortal study. |
| `cbioportal_get_study` | Retrieve one cBioPortal study by studyId: citation, platform sample counts, and molecular profiles. |
| `cbioportal_list_studies` | List public cBioPortal cancer genomics studies. |
| `cbioportal_mutation_frequency` | Compare the fraction of sequenced samples with at least one mutation in a gene across 1–12 cBioPortal studies. |
| `cbioportal_mutations_in_gene` | List somatic mutations for one HUGO symbol or Entrez gene ID in one cBioPortal study. |
| `gene_dependencies` | CRISPR knock-out dependency scores for one official CMP gene symbol. |
| `get_model` | Retrieve one Sanger Cell Model Passports model by SIDM id (case-insensitive prefix) or exact name/synonym. |
| `list_models` | List Sanger Cell Model Passports models (SIDM ids). |
| `search_genes` | Search Sanger Cell Model Passports genes by official CMP symbol (GET /genes). |
| `search_models` | Search Sanger Cell Model Passports models. |

### CellGuide

<a id="cellguide"></a>

Explore CZ CELLxGENE CellGuide cell types, marker genes and tissue context from its published atlas snapshots.

Sources: [CZ CELLxGENE CellGuide](https://cellxgene.cziscience.com/cellguide).

| Tool | What it does |
|---|---|
| `search_cell_types` | Search CZ CELLxGENE CellGuide cell types in the current snapshot's celltype_metadata.json. |
| `get_cell_type_info` | Retrieve Cell Ontology metadata and the CellGuide narrative for one cell type. |
| `get_marker_genes` | List marker genes for a CellGuide cell type from the current snapshot. |
| `get_source_data` | List CZ CELLxGENE Discover collections that contribute cells of this type in the CellGuide snapshot (source_collections/). |
| `get_cell_tissues` | List UBERON tissues in which a cell type appears in the human (NCBITaxon:9606) CellGuide ontology tree: ontology_tree/NCBITaxon_9606/celltype_to_tissue_mappi… |

### ChEMBL

<a id="chembl"></a>

Search ChEMBL molecules and retrieve compound properties, targets, assays, bioactivities and drug mechanisms.

Sources: [ChEMBL web services](https://chembl.gitbook.io/chembl-interface-documentation/web-services/chembl-data-web-services).

| Tool | What it does |
|---|---|
| `compound_search` | Search ChEMBL molecules by name or synonym, molecule identifier, or SMILES. |
| `drug_search` | Find ChEMBL parent drugs linked to a disease indication through EFO term or MeSH heading. |
| `get_admet` | Retrieve ChEMBL calculated molecule properties for one molecule identifier: molecular weight, ALogP, polar surface area, hydrogen-bond counts, rotatable bond… |
| `get_bioactivity` | Retrieve a bounded page of ChEMBL activity records for a molecule and/or target identifier. |
| `get_mechanism` | Retrieve curated ChEMBL mechanism-of-action records for a molecule and/or target identifier. |
| `target_search` | Search ChEMBL targets by identifier, preferred name, gene symbol, organism or target type. |

### Chemistry

<a id="chemistry"></a>

Retrieve chemical identifiers, structures, properties, ontology entries, biochemical reactions and binding measurements from PubChem, ChEBI, Rhea and BindingDB.

Sources: [PubChem](https://pubchem.ncbi.nlm.nih.gov/docs/pug-rest), [ChEBI](https://www.ebi.ac.uk/chebi/), [Rhea](https://www.rhea-db.org/help/sparql), [BindingDB](https://www.bindingdb.org/rwd/bind/BindingDBRESTfulAPI.jsp).

| Tool | What it does |
|---|---|
| `pubchem_search_compounds` | Resolve a chemical name, SMILES, InChIKey or CID to PubChem compound IDs with PUG REST. |
| `pubchem_get_compounds` | Retrieve computed PubChem properties for up to 50 CIDs. |
| `pubchem_similarity_search` | Synchronous 2D Tanimoto similarity search over PubChem (`fastsimilarity_2d`). |
| `pubchem_get_bioassay_summary` | Bioassay activity summary for one PubChem CID: assay IDs, outcomes, targets and potency when PubChem supplies them. |
| `pubchem_get_safety` | GHS classification for one PubChem CID from PUG-View, aggregated across SDS sources (signals, pictograms, hazard statements, precautionary codes). |
| `chebi_search` | Full-text search of ChEBI entities (names, synonyms, formulae, InChIKeys) via the public backend. |
| `chebi_get_entity` | Full ChEBI entity: structure, chemical data, roles and cross-references. |
| `chebi_get_ontology` | Outgoing and incoming ChEBI ontology relations for one entity (is a, has role, conjugate acid/base, functional parent, tautomer, enantiomer, and others). |
| `rhea_search_reactions` | Search Rhea master reactions through the public SPARQL endpoint. |
| `rhea_get_reaction` | One Rhea reaction: equation, status, transport/balance flags, EC numbers, PubMed citations, directional family IDs, and left/right participants with ChEBI ac… |
| `bindingdb_ligands_by_target` | Measured BindingDB affinities (Ki/Kd/IC50/EC50) for ligands of one UniProt target. |
| `bindingdb_targets_by_compound` | Protein targets with measured BindingDB affinities for compounds 2D-similar to a query SMILES. |

### Clinical Genomics

<a id="clinical-genomics"></a>

Retrieve CIViC variant evidence, ClinGen gene-disease and dosage assessments, and Open Targets target-disease associations.

Sources: [CIViC](https://docs.civicdb.org/en/latest/api.html), [ClinGen](https://search.clinicalgenome.org/kb/downloads), [Open Targets](https://platform-docs.opentargets.org/data-access/graphql-api).

| Tool | What it does |
|---|---|
| `civic_gene_variants` | List CIViC variants for one gene by internal CIViC gene id via GraphQL variants(geneId). |
| `civic_get_assertion` | Retrieve one CIViC assertion by internal id: AMP/ASCO/CAP tier, significance, disease, therapies and linked molecular profile. |
| `civic_get_evidence_item` | Retrieve one CIViC evidence item by internal id: evidence level A–E, type, direction, significance, disease, therapies, molecular profile and citation. |
| `civic_get_molecular_profile` | Retrieve one CIViC molecular profile by internal id, including parsed name and component variant ids. |
| `civic_get_variant` | Retrieve one CIViC variant by internal id, including aliases, variant types and gene/feature linkage. |
| `civic_search_assertions` | Search CIViC assertions through the GraphQL assertions connection. |
| `civic_search_diseases` | Search CIViC disease records by name substring through GraphQL diseases(name). |
| `civic_search_evidence` | Search CIViC evidence items through the GraphQL evidenceItems connection. |
| `civic_search_genes` | Find CIViC gene records by exact Entrez symbol through GraphQL genes(entrezSymbols). |
| `civic_search_molecular_profiles` | Search CIViC molecular profiles by name substring through GraphQL molecularProfiles(name). |
| `civic_search_therapies` | Search CIViC therapy records by name substring through GraphQL therapies(name). |
| `civic_search_variants` | Search CIViC variants by name substring through GraphQL variants(name), optionally scoped to a CIViC gene id. |
| `clingen_actionability` | ClinGen clinical actionability summaries from the Adult and Pediatric JSON APIs (flavor=flat). |
| `clingen_dosage_sensitivity` | ClinGen dosage sensitivity curations (haploinsufficiency and triplosensitivity) from search.clinicalgenome.org/api/dosage. |
| `clingen_gene_validity` | ClinGen gene-disease validity classifications from search.clinicalgenome.org/api/validity (Definitive, Strong, Moderate, Limited, Disputed, Refuted, No Known… |
| `clingen_variant_classifications` | ClinGen Evidence Repository VCEP variant pathogenicity classifications. |
| `open_targets_disease_drugs` | Known and investigational drugs for a disease from the Open Targets Platform GraphQL API (Disease.drugAndClinicalCandidates). |
| `open_targets_disease_targets` | Top associated targets for a disease ranked by Open Targets overall association score (Disease.associatedTargets, page index 0). |
| `open_targets_drug` | Drug annotation from the Open Targets Platform by ChEMBL identifier (drug(chemblId)), including drug type, maximum clinical stage and mechanisms of action. |
| `open_targets_graphql` | POST a read-only GraphQL query to the Open Targets Platform API (https://api.platform.opentargets.org/api/v4/graphql). |

### Clinical Trials

<a id="clinical-trials"></a>

Search ClinicalTrials.gov studies and inspect trial eligibility, interventions, outcomes, sponsors and study status.

Sources: [ClinicalTrials.gov API](https://clinicaltrials.gov/data-api/api).

| Tool | What it does |
|---|---|
| `search_trials` | Search ClinicalTrials.gov (API v2) for registered studies. |
| `get_trial_details` | Retrieve one ClinicalTrials.gov study by NCT ID. |
| `search_by_eligibility` | Find ClinicalTrials.gov studies whose eligibility constraints match a patient profile. |
| `search_by_sponsor` | Find ClinicalTrials.gov studies by lead sponsor name (query.lead / LeadSponsorName). |
| `search_investigators` | List investigators and site contacts from ClinicalTrials.gov studies matching an investigator name, institution, location, condition or status. |
| `analyze_endpoints` | Summarize protocol outcome measures from ClinicalTrials.gov. |

### Drug Regulatory

<a id="drug-regulatory"></a>

Search openFDA drug applications and labeling, filter regulatory records, and summarize selected application fields.

Sources: [openFDA Drugs@FDA](https://open.fda.gov/apis/drug/drugsfda/), [openFDA drug labels](https://open.fda.gov/apis/drug/label/).

| Tool | What it does |
|---|---|
| `count_drug_applications` | Count Drugs@FDA applications by one field (sponsor, dosage form, route, marketing status, TE code, or pharmacologic class). |
| `get_drug_application` | Fetch one Drugs@FDA application by NDA, ANDA, or BLA number (prefix plus six digits). |
| `get_drug_statistics` | Corpus snapshot of Drugs@FDA: application total, last_updated, marketing-status counts, and the top dosage forms, routes, and sponsors. |
| `get_generic_equivalents` | Find Drugs@FDA applications whose product active-ingredient set matches a brand-name reference. |
| `list_pharmacologic_classes` | List pharmacologic classes attached to Drugs@FDA records, with application counts. |
| `search_drug_applications` | Search FDA Drugs@FDA applications (NDA/ANDA/BLA) by brand, generic name, active ingredient, sponsor, marketing status, dosage form, route, pharmacologic clas… |
| `search_drug_labels` | Search FDA Structured Product Labels via openFDA /drug/label.json by substance, generic or brand name, route, or product type (HUMAN PRESCRIPTION DRUG / HUMA… |

### Expression

<a id="expression"></a>

Explore GTEx tissue expression and eQTL associations, and query the published PanglaoDB marker-gene snapshot.

Sources: [GTEx](https://gtexportal.org/home/apiPage), [PanglaoDB](https://panglaodb.se/faq.html).

| Tool | What it does |
|---|---|
| `gtex_calculate_eqtl` | Calculate a gene–variant eQTL in one GTEx tissue with GET /association/dyneqtl. |
| `gtex_dataset_info` | List GTEx dataset releases. |
| `gtex_eqtl_genes` | List eGenes (genes with at least one significant cis-eQTL) for a tissue. |
| `gtex_expression_summary` | Profile one gene across GTEx tissues: resolve a symbol or Ensembl ID to the pinned dataset's versioned GENCODE ID (GET /reference/gene), then rank tissues by… |
| `gtex_gene_expression` | Sample-level (not median) normalized expression. |
| `gtex_median_expression` | Median gene expression (TPM) for genes × tissues. |
| `gtex_multi_tissue_eqtls` | METASOFT multi-tissue eQTL meta-analysis. |
| `gtex_resolve_genes` | Resolve gene symbols or Ensembl IDs to versioned GENCODE IDs with GET /reference/gene. |
| `gtex_sample_info` | GTEx analysis-sample and donor metadata. |
| `gtex_single_tissue_eqtls` | Precomputed significant single-tissue eQTLs. |
| `gtex_tissue_sites` | List GTEx tissue site details for a pinned dataset. |
| `gtex_top_expressed_genes` | Top-n genes by median TPM in one tissue. |
| `panglaodb_cell_types_for_gene` | Look up PanglaoDB cell types for which a gene is listed as a marker. |
| `panglaodb_marker_genes` | Filter the frozen PanglaoDB cell-type marker table. |
| `panglaodb_options` | Enumerate distinct PanglaoDB marker-table values for use as panglaodb_marker_genes filters: species (verbatim, including dirty upstream tokens), organs (orga… |

### Genes Ontologies

<a id="genes-ontologies"></a>

Resolve gene and protein identifiers, browse biological ontologies and annotations, and query pathways with MyGene.info, UniProt, OLS, QuickGO, Reactome and KEGG.

Sources: [MyGene.info](https://docs.mygene.info/en/latest/), [UniProt](https://www.uniprot.org/help/api_retrieve_entries), [OLS](https://www.ebi.ac.uk/ols4/), [QuickGO](https://www.ebi.ac.uk/QuickGO/api/index.html), [Reactome](https://reactome.org/AnalysisService), [KEGG API and usage conditions](https://www.kegg.jp/kegg/rest/keggapi.html).

| Tool | What it does |
|---|---|
| `get_go_annotations` | Retrieve Gene Ontology annotations for one UniProt accession from EMBL-EBI QuickGO (GET /services/annotation/search). |
| `get_kegg_entries` | Retrieve KEGG entries (genes, pathways, compounds and other databases). |
| `get_ontology_term` | Look up one OLS4 term by ontology id plus CURIE, short form or IRI (GET /api/ontologies/{id}/terms). |
| `get_uniprot_entries` | Retrieve UniProtKB records for a batch of accessions through rest.uniprot.org search (one OR-query, at most 50 accessions). |
| `link_kegg_ids` | Cross-reference KEGG identifiers with GET /link/{target_db}/{ids} or convert outside identifiers with GET /conv/{target_db}/{ids} (https://www.kegg.jp/kegg/r… |
| `list_ontologies` | List ontologies in the EMBL-EBI Ontology Lookup Service (OLS4 GET /api/ontologies). |
| `map_reactome_pathways` | Map gene symbols or UniProt accessions to Reactome pathways via AnalysisService (POST /identifiers/ with a text/plain identifier list). |
| `query_genes` | Resolve gene symbols or identifiers through MyGene.info v3 batch query (POST /v3/query). |
| `search_kegg` | Search KEGG identifier and name fields. |
| `search_ontology_terms` | Search OLS4 term labels and synonyms (GET /api/search). |

### Genomes

<a id="genomes"></a>

Retrieve Ensembl genome annotations, homology, sequences and variants, and inspect UCSC genome assemblies and tracks. Coordinate conventions depend on the selected source.

Sources: [Ensembl REST](https://rest.ensembl.org/), [UCSC Genome Browser API](https://genome.ucsc.edu/goldenPath/help/api.html).

| Tool | What it does |
|---|---|
| `ensembl_homology` | Retrieve Ensembl Compara orthologues, paralogues or projections for one gene as condensed rows (no alignments). |
| `ensembl_lookup` | Look up one Ensembl gene, transcript or protein. |
| `ensembl_overlap_region` | List Ensembl features overlapping a genomic region. |
| `ensembl_sequence` | Fetch sequence from Ensembl. |
| `ensembl_vep_variant` | Predict variant consequences with Ensembl VEP. |
| `ensembl_xrefs` | List external cross-references for one Ensembl stable ID. |
| `ucsc_chrom_sizes` | List chromosome and contig names with sizes for a UCSC assembly. |
| `ucsc_conservation` | Summarise per-base conservation for a UCSC wiggle/bigWig track (default phyloP100way). |
| `ucsc_list_tracks` | List leaf tracks for a UCSC assembly. |
| `ucsc_tfbs_clusters` | ENCODE transcription-factor binding-site clusters overlapping a region. |
| `ucsc_track_data` | Fetch raw rows for any UCSC track in a region. |

### Human Genetics

<a id="human-genetics"></a>

Find GWAS Catalog associations, inspect eQTL Catalogue datasets and bounded summary-statistic regions, and query public PheWeb portals.

Sources: [GWAS Catalog](https://www.ebi.ac.uk/gwas/docs/api), [eQTL Catalogue](https://www.ebi.ac.uk/eqtl/Data_access/), [PheWeb](https://github.com/statgen/pheweb).

| Tool | What it does |
|---|---|
| `eqtl_associations` | Read eQTL Catalogue summary statistics using the official metadata and tabix-indexed HTTPS byte ranges; the retired REST API is not used. |
| `eqtl_list_datasets` | List datasets from the official eQTL Catalogue metadata (one study × tissue or cell type × quantification method), cached for the process lifetime. |
| `gwas_associations_for_gene` | List NHGRI-EBI GWAS Catalog v2 associations whose variants map to one HGNC gene symbol (Ensembl mapping, including flanking genes for intergenic variants). |
| `gwas_associations_for_trait` | List NHGRI-EBI GWAS Catalog v2 associations annotated to one EFO/MONDO/HP trait. |
| `gwas_associations_for_variant` | List NHGRI-EBI GWAS Catalog v2 associations for one dbSNP rsID. |
| `gwas_get_study` | Fetch one NHGRI-EBI GWAS Catalog v2 study by GCST accession. |
| `gwas_get_variant` | Fetch one NHGRI-EBI GWAS Catalog v2 variant record (GRCh38 location, mapped genes, consequence) by dbSNP rsID. |
| `gwas_search_studies` | Search NHGRI-EBI GWAS Catalog v2 studies by EFO id, exact EFO trait label, and/or PubMed id (filters combine). |
| `gwas_search_traits` | Search NHGRI-EBI GWAS Catalog v2 EFO trait annotations by case-insensitive label substring. |
| `phewas_finngen_gene` | Gene-region PheWAS from the FinnGen R12 public PheWeb (GRCh38): for each disease endpoint, the best-associated variant in the padded gene region. |
| `phewas_instances` | List the public PheWeb PheWAS portals this domain can query. |
| `phewas_list_phenotypes` | List disease endpoints from a PheWeb instance that publishes /api/phenos (currently FinnGen R12). |
| `phewas_search_phenotypes` | Search a PheWeb instance's phenotype autocomplete by free text (disease name, code, and on some instances gene or rsID). |
| `phewas_variant` | PheWAS for one variant against every phenotype in a public PheWeb portal, most-significant first. |

### Literature

<a id="literature"></a>

Search scholarly works through OpenAlex and arXiv, and retrieve publication metadata and available access links.

Sources: [OpenAlex](https://docs.openalex.org/), [arXiv API](https://info.arxiv.org/help/api/user-manual.html), [arXiv API usage terms](https://info.arxiv.org/help/api/tou.html).

| Tool | What it does |
|---|---|
| `openalex_search_works` | Search OpenAlex scholarly works by text, year, type, venue, or open-access status. |
| `openalex_get_work` | Fetch one OpenAlex work by OpenAlex W-id, openalex.org URL, or DOI. |
| `openalex_get_author` | Fetch one OpenAlex author profile by A-id, openalex.org URL, or ORCID, optionally with a bounded sample of that author's most-cited works. |
| `openalex_search_authors` | Search OpenAlex author profiles by name. |
| `openalex_citations` | List works that cite a given OpenAlex work (incoming citation graph). |
| `openalex_references` | List the works a given OpenAlex work cites. |
| `openalex_venue_info` | Look up OpenAlex sources (journals, repositories, conferences) by S-id, ISSN, source URL, or name. |
| `arxiv_search` | Search arXiv preprints through the official Atom API. |
| `arxiv_get_papers` | Fetch arXiv paper metadata, including abstracts, for a batch of identifiers. |

### Omics Archives

<a id="omics-archives"></a>

Discover experiments, studies and file references in GEO, ArrayExpress, MetaboLights, MGnify and PRIDE Archive.

Sources: [NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/info/geo_paccess.html), [ArrayExpress](https://www.ebi.ac.uk/biostudies/arrayexpress/help), [MetaboLights](https://www.ebi.ac.uk/metabolights/), [MGnify](https://www.ebi.ac.uk/metagenomics/), [PRIDE](https://www.ebi.ac.uk/pride/).

| Tool | What it does |
|---|---|
| `arrayexpress_get_experiment` | Retrieve one ArrayExpress functional-genomics experiment from the EMBL-EBI BioStudies JSON API (GET /studies/{accession}). |
| `arrayexpress_get_experiment_files` | List files declared on an ArrayExpress BioStudies submission (GET /studies/{accession}) together with the /info FTP and HTTP base links when present. |
| `arrayexpress_get_experiment_samples` | Parse the MAGE-TAB SDRF of an ArrayExpress experiment into per-sample rows (characteristics, factor values, assay/data-file columns). |
| `arrayexpress_search_experiments` | Search the ArrayExpress collection through BioStudies GET /arrayexpress/search. |
| `geo_get_series` | Fetch NCBI GEO series (GSE) metadata. |
| `geo_search_series` | Search NCBI GEO DataSets (ESearch db=gds) and return a bounded ESummary page. |
| `metabolights_get_studies` | Fetch public MetaboLights studies (MTBLSnnn). |
| `metabolights_get_study_files` | List files for a public MetaboLights study. |
| `metabolights_list_studies` | List public MetaboLights study accessions. |
| `metabolights_search_data_files` | Search a public MetaboLights study's FILES tree. |
| `mgnify_get_studies` | Retrieve MGnify metagenomics studies (MGYSnnnnnnnn). |
| `mgnify_get_study_analyses` | List analyses for one MGnify study. |
| `mgnify_search_studies` | Search MGnify studies through API v2. |
| `pride_find_projects_for_protein` | Find PRIDE Archive projects whose identifications include a protein (typically a UniProt accession). |
| `pride_get_projects` | Fetch PRIDE Archive project metadata (PXD, PAD or PRD accessions). |
| `pride_search_project_proteins` | List protein evidence rows for one PRIDE affinity-proteomics project. |
| `pride_search_projects` | Search PRIDE Archive proteomics projects. |

### Protein Annotation

<a id="protein-annotation"></a>

Inspect protein domains and signatures with InterPro/Pfam, tissue and cell annotations from the Human Protein Atlas, and STRING protein associations.

Sources: [InterPro](https://www.ebi.ac.uk/interpro/), [Human Protein Atlas](https://www.proteinatlas.org/about/help/dataaccess), [STRING](https://string-db.org/help/api/).

| Tool | What it does |
|---|---|
| `get_domain_architecture` | Retrieve InterPro domain architecture for UniProt proteins. |
| `get_interpro_entry` | Fetch one InterPro entry (IPRxxxxxx) or Pfam family (PFxxxxx). |
| `get_pfam_clan` | Fetch a Pfam clan (InterPro set CLxxxx). |
| `get_pfam_family_proteins` | List UniProt proteins matching a Pfam family. |
| `get_pfam_family_proteomes` | Report UniProt proteomes that contain a Pfam family. |
| `get_protein_atlas_gene` | Retrieve a Human Protein Atlas gene record. |
| `get_string_best_similarity_hits` | Map gene symbols to STRING IDs then GET/POST /api/json/homology_best for the best Smith–Waterman hit of each protein in a target species. |
| `get_string_network` | Map gene symbols to STRING v12.0 identifiers then retrieve the interaction network. |
| `get_string_similarity_scores` | Map gene symbols then retrieve Smith–Waterman bitscores among them. |
| `map_string_ids` | Map gene symbols, synonyms or UniProt accessions to STRING v12.0 protein identifiers. |
| `search_interpro_entries` | Keyword search of InterPro or a member database. |
| `search_pfam_clans` | Keyword search of Pfam clans (InterPro sets). |
| `search_protein_atlas` | Column-selected Human Protein Atlas search. |

### PubMed

<a id="pubmed"></a>

Search biomedical literature, retrieve PubMed records and related articles, convert identifiers, and access available open full text and access metadata through NCBI and Europe PMC.

Sources: [PubMed](https://pubmed.ncbi.nlm.nih.gov/about/), [NCBI E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25501/), [Europe PMC](https://europepmc.org/RestfulWebService).

| Tool | What it does |
|---|---|
| `search_articles` | Search PubMed with an Entrez query. |
| `get_article_metadata` | Retrieve NCBI PubMed metadata for up to 200 PMIDs: citation summaries, article identifiers and abstracts when available. |
| `convert_article_ids` | Convert a same-type batch of PMID, PMCID or DOI identifiers with the NCBI PMC ID Converter. |
| `find_related_articles` | Find Entrez records linked to PubMed articles with NCBI ELink. |
| `lookup_article_by_citation` | Match bibliographic citations to PubMed IDs with NCBI ECitMatch. |
| `get_full_text_article` | Retrieve Open Access full-text XML from Europe PMC for PMC articles. |
| `get_copyright_status` | Report metadata availability, accessible full text, and stated licenses for PubMed articles using Europe PMC core metadata and PMC ID Converter embargo fields. |

### Regulation

<a id="regulation"></a>

Find ENCODE experiments and regulatory data, JASPAR transcription-factor motifs, and UniBind binding-site evidence.

Sources: [ENCODE](https://www.encodeproject.org/help/rest-api/), [JASPAR](https://jaspar.elixir.no/api/overview), [UniBind](https://unibind.uio.no/api/overview).

| Tool | What it does |
|---|---|
| `encode_search_experiments` | Search ENCODE functional-genomics experiments through the portal JSON search API. |
| `encode_search_biosamples` | Search ENCODE biosamples (cell lines, tissues, primary cells) through the portal JSON search API. |
| `encode_list_files` | List ENCODE data files through the portal JSON search API. |
| `encode_get_experiment` | Retrieve one ENCODE experiment by accession (ENCSR…). |
| `encode_get_file` | Retrieve one ENCODE file record by accession (ENCFF…). |
| `encode_get_biosample` | Retrieve one ENCODE biosample by accession (ENCBS…). |
| `jaspar_get_matrix` | Retrieve one JASPAR transcription-factor profile by versioned matrix id (for example MA0002.2), including the position frequency matrix, species, collection… |
| `jaspar_matrix_versions` | List released versions of a JASPAR base matrix id (for example MA0002). |
| `jaspar_list_matrices` | List JASPAR TF binding profiles. |
| `jaspar_list_species` | List species that have JASPAR profiles (NCBI tax_id and scientific name). |
| `jaspar_list_taxa` | List JASPAR taxonomic groups. |
| `jaspar_list_collections` | List JASPAR collections. |
| `jaspar_list_releases` | List JASPAR database releases. |
| `unibind_search_tfbs` | Search UniBind ChIP-seq datasets with direct TF–DNA predictions. |
| `unibind_get_dataset` | Retrieve one UniBind dataset by tf_id (identifier.cell_line.TF, as returned by unibind_search_tfbs). |
| `unibind_tfbs_in_region` | Return UniBind 2021 TF binding sites overlapping a genomic interval via the UCSC Genome Browser hubApi (GET /getData/track) against UniBind's public Robust o… |

### Research Resources

<a id="research-resources"></a>

Search antibody records and RRIDs in the Antibody Registry, and discover funding opportunities through Grants.gov.

Sources: [Antibody Registry](https://www.antibodyregistry.org/), [Grants.gov API](https://www.grants.gov/api/api-guide).

| Tool | What it does |
|---|---|
| `search_antibodies` | Search the Antibody Registry (RRID:SCR_006397) by antibody name, target, catalog number or clone. |
| `get_antibody` | Retrieve Antibody Registry records for one accession or RRID (3643095, AB_3643095, or RRID:AB_3643095). |
| `find_antibodies_by_catalog` | Find Antibody Registry records whose catalogNum or listed catAlt alternatives equal a vendor catalog number (case-insensitive). |
| `get_antibody_registry_stats` | Return Antibody Registry size and last-update date. |
| `search_grants` | Search Grants.gov funding opportunities. |

### RNA

<a id="rna"></a>

Explore Rfam RNA families, annotations, alignments and covariance models, or submit a bounded sequence search.

Sources: [Rfam API](https://docs.rfam.org/en/latest/api.html).

| Tool | What it does |
|---|---|
| `accession_to_id` | Convert an Rfam accession (RF00001) to its family id. |
| `get_covariance_model` | Download the Infernal covariance model for an Rfam family from https://rfam.org/family/{id}/cm. |
| `get_family` | Retrieve Rfam family metadata by accession (RF00001) or family id from https://rfam.org/family/{id}?content-type=application/json. |
| `get_seed_alignment` | Download the Rfam SEED alignment from https://rfam.org/family/{id}/alignment. |
| `get_sequence_regions` | List FULL-alignment sequence regions for an Rfam family from https://rfam.org/family/{id}/regions as a bounded page. |
| `get_structure_mapping` | Retrieve PDB residue mappings for an Rfam family from https://rfam.org/family/{id}/structures?content-type=application/json. |
| `get_tree` | Download the Rfam seed phylogenetic tree in NHX/Newick form from https://rfam.org/family/{id}/tree. |
| `id_to_accession` | Convert an Rfam family id to its accession (RF00001). |
| `search_sequence` | Search one DNA/RNA sequence against the Rfam covariance-model library. |

### Structures Interactions

<a id="structures-interactions"></a>

Search RCSB PDB structures, AlphaFold predictions, EMDB maps, Complex Portal complexes and IntAct molecular interactions.

Sources: [RCSB PDB](https://www.rcsb.org/), [AlphaFold DB](https://alphafold.ebi.ac.uk/), [EMDB](https://www.ebi.ac.uk/emdb/), [Complex Portal](https://www.ebi.ac.uk/complexportal/), [IntAct](https://www.ebi.ac.uk/intact/).

| Tool | What it does |
|---|---|
| `alphafold_check_coverage` | Check AlphaFold DB coverage for up to 40 unique UniProt accessions. |
| `alphafold_get_prediction` | Retrieve AlphaFold DB predicted-structure metadata for one UniProt accession. |
| `complexportal_get_complexes` | Fetch curated Complex Portal records by CPX accession from the EBI Complex Portal web service. |
| `complexportal_search_by_participant` | Search Complex Portal for complexes that mention a participant accession (UniProt, ChEBI or RNAcentral). |
| `emdb_get_entries` | Fetch EMDB cryo-EM entry metadata for up to 25 accessions (EMD-1234, emd-1234 or 1234). |
| `emdb_get_entry_section` | Fetch one detailed metadata section for EMDB entries: publications (primary and auxiliary citations), map (dimensions, voxel size, statistics, contour, symme… |
| `emdb_get_validation` | Fetch EMDB validation-analysis metrics (Q-score, atom inclusion, contour recommendations, FSC-derived resolution, volume estimates). |
| `emdb_search_entries` | Search EMDB with a Solr/Lucene query against GET /search/{query}. |
| `intact_build_network` | Build a depth-1 IntAct binary-interaction network around UniProt seed accessions. |
| `intact_fetch_interactions` | Search IntAct binary interactions with a UniProt accession, gene symbol or MIQL query via the Interaction Search service. |
| `intact_get_interaction_details` | Retrieve curated detail for one IntAct interaction accession (EBI-…) from the graph data service: type, host, detection method, publication, cross-references… |
| `intact_get_interactor` | Resolve a UniProt accession, gene symbol or IntAct interactor AC to IntAct interactor records. |
| `pdb_get_entities` | Retrieve polymer-entity metadata for one PDB entry from the RCSB Data API, including polymer type, chain IDs, source organisms, UniProt mappings and SIFTS-al… |
| `pdb_get_ligands` | List bound nonpolymer ligands for one PDB entry from the RCSB Data API, with chemical-component formula, InChIKey and stereo SMILES when served. |
| `pdb_get_structures` | Fetch entry-level RCSB PDB summaries for up to 25 unique PDB IDs: title, experimental methods, resolution, determination methodology, dates, assembly/entity… |
| `pdb_search_structures` | Search RCSB PDB entries with the Search API v2. |

### Variants

<a id="variants"></a>

Look up CADD variant scores, gnomAD population frequencies, ClinVar interpretations and dbSNP records.

Sources: [CADD API and usage conditions](https://cadd.gs.washington.edu/api), [gnomAD](https://gnomad.broadinstitute.org/), [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/), [dbSNP](https://www.ncbi.nlm.nih.gov/snp/).

| Tool | What it does |
|---|---|
| `cadd_position_scores` | Return CADD raw and PHRED scores for every possible SNV at one nuclear position (up to three alts). |
| `cadd_range_scores` | Return CADD raw and PHRED scores for every SNV in a nuclear window of at most 100 bp (1-based inclusive). |
| `cadd_variant_score` | Return the CADD raw and PHRED score for one nuclear SNV (chrom, pos, ref, alt). |
| `get_variant` | Look up one gnomAD short variant by chrom-pos-ref-alt on the chosen dataset and return population allele counts. |
| `search_variants` | Search gnomAD for variant IDs matching an rsID, a chrom-pos-ref-alt ID, or a prefix. |
| `gene_variants` | List gnomAD short variants in one gene (HGNC symbol or Ensembl gene ID). |
| `gene_constraint` | Fetch gnomAD gene constraint metrics (pLI, observed/expected LoF/missense/synonymous ratios with 90% CI, z-scores) for one HGNC symbol or Ensembl gene ID. |
| `region_variants` | List gnomAD short variants in a nuclear genomic window of at most 1 Mb (1-based inclusive). |
| `liftover_variant` | Map a chrom-pos-ref-alt variant ID between GRCh37 and GRCh38 using gnomAD's liftover table. |
| `clinvar_variants` | List ClinVar variants in a gene as mirrored by gnomAD, including clinical significance, review status and gold stars. |
| `structural_variants` | List gnomAD structural variants overlapping a gene. |
| `get_structural_variant` | Look up one gnomAD structural variant by its release-specific identifier (for example DEL_chr17_599b1512 in gnomad_sv_r4). |
| `mitochondrial_variants` | List gnomAD mitochondrial variants with heteroplasmy-aware counts (ac_het, ac_hom, max_heteroplasmy) for one MT gene or a chrM window. |
| `clinvar_search` | Search live NCBI ClinVar (ESearch+ESummary, db=clinvar) and return variation records with germline, somatic clinical-impact and oncogenicity classifications,… |
| `clinvar_get_records` | Fetch live NCBI ClinVar variation records for up to 50 VCV/RCV accessions or bare variation IDs. |
| `clinvar_variant_by_rsid` | Return live NCBI ClinVar variation records that reference a dbSNP rsID (one rsID can map to several VCVs). |
| `dbsnp_get_rsids` | Fetch NCBI Variation Services RefSNP records for up to 20 rsIDs: GRCh38/GRCh37 placements, alleles, gene context, per-study frequencies and ClinVar xrefs. |
| `dbsnp_search_by_region` | List dbSNP rsIDs in a genomic window via ESearch db=snp (Variation Services has no region endpoint). |

### ZINC

<a id="zinc"></a>

Find purchasable compounds by ZINC identifier, search similar molecules through SmallWorld, and inspect 3D tranche metadata and download references.

Sources: [ZINC / CartBlanche22](https://cartblanche22.docking.org/), [SmallWorld API](https://wiki.docking.org/index.php?title=How_to_use_SmallWorld_API).

| Tool | What it does |
|---|---|
| `zinc_search_by_id` | Look up purchasable ZINC22/ZINC20 compounds by ZINC identifier through CartBlanche22. |
| `zinc_search_by_smiles` | Search the active public SmallWorld ZINC20 for-sale index by SMILES. |
| `zinc_search_by_supplier` | Resolve vendor catalog numbers to ZINC substances through CartBlanche22 /catitems.txt. |
| `zinc_get_3d` | Locate docking-ready 3D conformers for ZINC compounds. |
| `zinc_random_sample` | Draw a random sample of purchasable ZINC22 compounds through CartBlanche22 /substance/random.json and its dedicated /substance/random/{task}.json polling route. |

## Next

- [Skills](Skills) — 34 bundled workflows, custom MCP, plugins
- [Configuration](Configuration) — credentials and connections
- [Getting Started](Getting-Started) — install and the demo
