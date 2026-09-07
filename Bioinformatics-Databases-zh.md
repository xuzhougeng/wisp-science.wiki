*[English](Bioinformatics-Databases) · 简体中文*

# 科研数据库（MCP）

v1.9.0 把公开生物/化学检索做成**进程内的原生 catalog**（`mcp_bio`），不再启动 Python MCP 子进程，也不再附带 ketcher。设置页上的精选连接器是 **23 个域、共 247 个工具**，覆盖约 80 个上游数据库。侧栏能力行里的 MCP 计数是**已启用的连接器数量**，不是 23 个独立服务器。

内置 Agent 先用 `search_mcp_tools` 发现工具，再用 `use_mcp_tool` 调用。**不要猜工具名**；说清数据库或目标即可。完整 schema 不会塞进每一轮提示词。

开关在 **设置 → 连接**。自定义 stdio / HTTP MCP（Notion、Parallel Search、插件服务器等）走同一页的 **Add connection**，与这份原生 catalog 分开。

技能工作流见 **[技能](Skills-zh)**。

## 怎么用

- 在提示词里写数据库或目标，例如「只用 PubMed 查 plant single-cell transcriptomics，给出 PMID」。
- 关掉某个域：在 **设置 → 连接** 关闭对应连接器，然后新建会话或等空闲 Agent 重建。
- CLI 可用 `WISP_MCP_PKG=mcp_pubmed`（或任意 `mcp_<domain>`）只挂一个域；默认 `mcp_bio` 挂全部已实现域。`WISP_MCP_COMMAND` 会**整份替换**内置 catalog。
- NCBI / OpenAlex 等联系方式与密钥在 **设置 → 凭据**，只进操作系统钥匙串。
- 结果几乎都是**有界页**：有总数、缺记录列表和来源 URL。不要把一页当成全库导出。

## 使用边界

- **KEGG**：面向学术使用 KEGG 网站/API；非学术用途需要 Pathway Solutions 的商业许可。客户端查询 `rest.kegg.jp`，不重新分发 KEGG 数据库。
- **CADD**：受上游 API 使用条件约束。
- **PanglaoDB**：查询的是已发布标记基因快照，不是实时全库。
- **Sanger Cell Model Passports**：工具说明里带有学术/非商业使用提示。
- **ZINC SmallWorld**：公开在售索引是 ZINC20，不是穷尽的 ZINC22。
- **PubMed 全文 / 版权**：开放获取标志**不是**再利用授权；已停用的 PMC OA Web Service 不会被调用。
- 检索是对你明确查询的数据库发 HTTPS 请求。密钥不进 SQLite。

## 23 个连接器

| 连接器 | 包名 | 工具数 | 上游 |
|---|---|---:|---|
| [BioMart](#biomart) | `mcp_biomart` | 8 | Ensembl BioMart, Ensembl usage terms |
| [bioRxiv](#biorxiv) | `mcp_biorxiv` | 7 | bioRxiv / medRxiv API |
| [癌症模型](#cancer-models) | `mcp_cancer_models` | 11 | cBioPortal, Sanger Cell Model Passports |
| [CellGuide](#cellguide) | `mcp_cellguide` | 5 | CZ CELLxGENE CellGuide |
| [ChEMBL](#chembl) | `mcp_chembl` | 6 | ChEMBL web services |
| [化学](#chemistry) | `mcp_chemistry` | 12 | PubChem, ChEBI, Rhea, BindingDB |
| [临床基因组学](#clinical-genomics) | `mcp_clinical_genomics` | 20 | CIViC, ClinGen, Open Targets |
| [临床试验](#clinical-trials) | `mcp_clinical_trials` | 6 | ClinicalTrials.gov API |
| [药品监管](#drug-regulatory) | `mcp_drug_regulatory` | 7 | openFDA Drugs@FDA, openFDA drug labels |
| [表达](#expression) | `mcp_expression` | 15 | GTEx, PanglaoDB |
| [基因与本体](#genes-ontologies) | `mcp_genes_ontologies` | 10 | MyGene.info, UniProt, OLS, QuickGO, Reactome, KEGG API and usage conditions |
| [基因组](#genomes) | `mcp_genomes` | 11 | Ensembl REST, UCSC Genome Browser API |
| [人类遗传学](#human-genetics) | `mcp_human_genetics` | 14 | GWAS Catalog, eQTL Catalogue, PheWeb |
| [文献](#literature) | `mcp_literature` | 9 | OpenAlex, arXiv API, arXiv API usage terms |
| [组学归档](#omics-archives) | `mcp_omics_archives` | 17 | NCBI GEO, ArrayExpress, MetaboLights, MGnify, PRIDE |
| [蛋白注释](#protein-annotation) | `mcp_protein_annotation` | 13 | InterPro, Human Protein Atlas, STRING |
| [PubMed](#pubmed) | `mcp_pubmed` | 7 | PubMed, NCBI E-utilities, Europe PMC |
| [调控](#regulation) | `mcp_regulation` | 16 | ENCODE, JASPAR, UniBind |
| [研究资源](#research-resources) | `mcp_research_resources` | 5 | Antibody Registry, Grants.gov API |
| [RNA](#rna) | `mcp_rna` | 9 | Rfam API |
| [结构与相互作用](#structures-interactions) | `mcp_structures_interactions` | 16 | RCSB PDB, AlphaFold DB, EMDB, Complex Portal, IntAct |
| [变异](#variants) | `mcp_variants` | 18 | CADD API and usage conditions, gnomAD, ClinVar, dbSNP |
| [ZINC](#zinc) | `mcp_zinc` | 5 | ZINC / CartBlanche22, SmallWorld API |

## 按域列出全部工具

工具名是调用时的标识符，保持英文。说明来自与调度共用的 Rust `catalog()`。

### BioMart

<a id="biomart"></a>

通过 Ensembl BioMart 查询基因组注释、转换标识符并查找交叉引用。可先浏览数据库、物种数据集、属性和筛选条件，再获取查询结果。

来源：[Ensembl BioMart](https://www.ensembl.org/info/data/biomart/index.html)、[Ensembl usage terms](https://www.ensembl.org/info/about/legal/disclaimer.html)。

| 工具 | 做什么 |
|---|---|
| `list_marts` | 列出 Ensembl BioMart 的 mart 数据库 |
| `list_datasets` | 列出某个 mart 下的物种/数据集 |
| `list_common_attributes` | 列出数据集 Features 页上的常用属性 |
| `list_all_attributes` | 列出数据集的全部 BioMart 属性（含同源、芯片页） |
| `list_filters` | 列出数据集可用的筛选条件 |
| `get_data` | 按属性与筛选条件查询有界 TSV 结果表 |
| `get_translation` | 在两个 BioMart 属性之间翻译单个标识符 |
| `batch_translate` | 一次把最多 200 个标识符在两个属性之间翻译 |

### bioRxiv

<a id="biorxiv"></a>

检索 bioRxiv、medRxiv 预印本，查看稿件版本与正式发表链接，并获取学科、资助方和使用统计。

来源：[bioRxiv / medRxiv API](https://api.biorxiv.org/)。

| 工具 | 做什么 |
|---|---|
| `get_categories` | 列出 bioRxiv Content API 接受的 27 个学科分类 |
| `get_content_statistics` | 获取 bioRxiv 平台新稿与修订预印本计数 |
| `get_preprint` | 按 DOI 取一篇 bioRxiv/medRxiv 预印本的全部版本 |
| `get_usage_statistics` | 获取摘要浏览、全文浏览和 PDF 下载次数 |
| `search_by_funder` | 按资助方 ROR 标识分页浏览预印本 |
| `search_preprints` | 分页浏览 bioRxiv/medRxiv 预印本元数据（无关键词检索） |
| `search_published_preprints` | 分页浏览预印本到期刊的发表链接 |

### 癌症模型

<a id="cancer-models"></a>

浏览 cBioPortal 癌症研究、分子谱、样本和临床数据，以及 Sanger Cell Model Passports 中的癌症模型。

来源：[cBioPortal](https://docs.cbioportal.org/web-API-and-Clients/)、[Sanger Cell Model Passports](https://depmap.sanger.ac.uk/documentation/api/)。

| 工具 | 做什么 |
|---|---|
| `cbioportal_clinical_attributes` | 列出某项 cBioPortal 研究的临床属性 |
| `cbioportal_cna_in_gene` | 取某基因在一项研究中的离散拷贝数（GISTIC −2..2） |
| `cbioportal_get_study` | 按 studyId 取一项 cBioPortal 研究的引用、平台样本数和分子谱 |
| `cbioportal_list_studies` | 列出公开的 cBioPortal 癌症基因组学研究 |
| `cbioportal_mutation_frequency` | 比较 1–12 项研究中某基因的突变样本比例 |
| `cbioportal_mutations_in_gene` | 列出某基因在一项研究中的体细胞突变 |
| `gene_dependencies` | 按 CMP 基因符号取 CRISPR 敲除依赖分数 |
| `get_model` | 按 SIDM 或精确名称取一个 Sanger Cell Model Passports 模型 |
| `list_models` | 列出 Sanger Cell Model Passports 模型（可按组织/癌种过滤） |
| `search_genes` | 按官方 CMP 符号搜索 Sanger 基因 |
| `search_models` | 按关键词搜索 Sanger 细胞模型 |

### CellGuide

<a id="cellguide"></a>

基于 CZ CELLxGENE CellGuide 的图谱快照，浏览细胞类型、标记基因及其组织背景。

来源：[CZ CELLxGENE CellGuide](https://cellxgene.cziscience.com/cellguide)。

| 工具 | 做什么 |
|---|---|
| `search_cell_types` | 在 CellGuide 快照中搜索细胞类型 |
| `get_cell_type_info` | 取一个细胞类型的 Cell Ontology 元数据与叙事 |
| `get_marker_genes` | 列出某细胞类型的标记基因 |
| `get_source_data` | 列出贡献该细胞类型的 CELLxGENE 数据集 |
| `get_cell_tissues` | 列出该细胞类型出现的 UBERON 组织 |

### ChEMBL

<a id="chembl"></a>

搜索 ChEMBL 分子，查询化合物性质、靶点、实验、活性数据和药物作用机制。

来源：[ChEMBL web services](https://chembl.gitbook.io/chembl-interface-documentation/web-services/chembl-data-web-services)。

| 工具 | 做什么 |
|---|---|
| `compound_search` | 按名称、标识符或 SMILES 搜索 ChEMBL 分子 |
| `drug_search` | 按疾病 EFO/MeSH 查找关联的 ChEMBL 药物 |
| `get_admet` | 取一个分子的计算性质（分子量、ALogP、QED 等） |
| `get_bioactivity` | 取分子和/或靶点的有界活性记录页 |
| `get_mechanism` | 取分子和/或靶点的作用机制记录 |
| `target_search` | 按标识符、名称、基因符号、物种或类型搜索靶点 |

### 化学

<a id="chemistry"></a>

从 PubChem、ChEBI、Rhea 和 BindingDB 查询化学标识符、结构、性质、本体条目、生化反应及结合测量数据。

来源：[PubChem](https://pubchem.ncbi.nlm.nih.gov/docs/pug-rest)、[ChEBI](https://www.ebi.ac.uk/chebi/)、[Rhea](https://www.rhea-db.org/help/sparql)、[BindingDB](https://www.bindingdb.org/rwd/bind/BindingDBRESTfulAPI.jsp)。

| 工具 | 做什么 |
|---|---|
| `pubchem_search_compounds` | 按名称、SMILES、InChIKey 或 CID 解析 PubChem 化合物 |
| `pubchem_get_compounds` | 取最多 50 个 CID 的计算性质 |
| `pubchem_similarity_search` | 按 SMILES 做同步 2D Tanimoto 相似搜索 |
| `pubchem_get_bioassay_summary` | 取一个 CID 的生物测定活性摘要 |
| `pubchem_get_safety` | 取一个 CID 的 GHS 分类（信号、象形图、危害声明） |
| `chebi_search` | 按名称、同义词、分子式或 InChIKey 搜索 ChEBI |
| `chebi_get_entity` | 取完整 ChEBI 实体（结构、化学数据、角色、交叉引用） |
| `chebi_get_ontology` | 取一个实体的出入本体关系 |
| `rhea_search_reactions` | 通过 SPARQL 搜索 Rhea 主反应 |
| `rhea_get_reaction` | 取一个 Rhea 反应的方程式、EC、引用和底物 |
| `bindingdb_ligands_by_target` | 取一个 UniProt 靶点的 BindingDB 亲和力配体 |
| `bindingdb_targets_by_compound` | 按查询 SMILES 的 2D 相似化合物找 BindingDB 靶点 |

### 临床基因组学

<a id="clinical-genomics"></a>

查询 CIViC 变异证据、ClinGen 基因与疾病及剂量敏感性评估，以及 Open Targets 靶点与疾病关联。

来源：[CIViC](https://docs.civicdb.org/en/latest/api.html)、[ClinGen](https://search.clinicalgenome.org/kb/downloads)、[Open Targets](https://platform-docs.opentargets.org/data-access/graphql-api)。

| 工具 | 做什么 |
|---|---|
| `civic_gene_variants` | 按 CIViC 基因 id 列出该基因的变异 |
| `civic_get_assertion` | 取一条 CIViC assertion（分级、疾病、疗法、分子谱） |
| `civic_get_evidence_item` | 取一条 CIViC 证据项（级别、类型、方向、引用） |
| `civic_get_molecular_profile` | 取一个分子谱及其组成变异 id |
| `civic_get_variant` | 取一个 CIViC 变异（别名、类型、基因关联） |
| `civic_search_assertions` | 搜索 CIViC assertions |
| `civic_search_diseases` | 按名称子串搜索 CIViC 疾病 |
| `civic_search_evidence` | 搜索 CIViC 证据项 |
| `civic_search_genes` | 按精确 Entrez 符号查找 CIViC 基因 |
| `civic_search_molecular_profiles` | 按名称子串搜索分子谱 |
| `civic_search_therapies` | 按名称子串搜索疗法 |
| `civic_search_variants` | 按名称子串搜索变异（可限定基因） |
| `clingen_actionability` | 取 ClinGen 成人/儿科临床可操作性摘要 |
| `clingen_dosage_sensitivity` | 取 ClinGen 剂量敏感性（单倍不足/三倍敏感） |
| `clingen_gene_validity` | 取 ClinGen 基因–疾病有效性分级 |
| `clingen_variant_classifications` | 取 ClinGen VCEP 变异致病性分类 |
| `open_targets_disease_drugs` | 取某疾病的已知与在研药物 |
| `open_targets_disease_targets` | 按综合关联分列出疾病的顶级靶点 |
| `open_targets_drug` | 按 ChEMBL id 取药物注释与最高临床阶段 |
| `open_targets_graphql` | 向 Open Targets Platform 发送只读 GraphQL 查询 |

### 临床试验

<a id="clinical-trials"></a>

检索 ClinicalTrials.gov 临床研究，查看入组条件、干预措施、结局指标、申办方与研究状态。

来源：[ClinicalTrials.gov API](https://clinicaltrials.gov/data-api/api)。

| 工具 | 做什么 |
|---|---|
| `search_trials` | 按病况、干预、申办方、地点、分期或状态检索 ClinicalTrials.gov |
| `get_trial_details` | 按 NCT ID 取一项研究的方案、入组、终点和状态 |
| `search_by_eligibility` | 按患者画像匹配入组条件 |
| `search_by_sponsor` | 按主要申办方名称检索研究 |
| `search_investigators` | 列出匹配的研究者与中心联系人 |
| `analyze_endpoints` | 汇总方案结局指标（单研究或一批 NCT） |

### 药品监管

<a id="drug-regulatory"></a>

检索 openFDA 药品申请和说明书，筛选监管记录并汇总指定申请字段。

来源：[openFDA Drugs@FDA](https://open.fda.gov/apis/drug/drugsfda/)、[openFDA drug labels](https://open.fda.gov/apis/drug/label/)。

| 工具 | 做什么 |
|---|---|
| `count_drug_applications` | 按申办方、剂型、给药途径、上市状态等计 Drugs@FDA 申请数 |
| `get_drug_application` | 按 NDA/ANDA/BLA 号取一份申请 |
| `get_drug_statistics` | Drugs@FDA 语料快照：总数、更新日期、状态与热门剂型 |
| `get_generic_equivalents` | 按品牌药活性成分集合找仿制药申请 |
| `list_pharmacologic_classes` | 列出 Drugs@FDA 中的药理学分类及申请数 |
| `search_drug_applications` | 按商品名、通用名、成分、申办方等搜索 Drugs@FDA |
| `search_drug_labels` | 搜索 FDA 结构化产品说明书（SPL） |

### 表达

<a id="expression"></a>

查询 GTEx 组织表达和 eQTL 关联，以及 PanglaoDB 已发布快照中的细胞标记基因。

来源：[GTEx](https://gtexportal.org/home/apiPage)、[PanglaoDB](https://panglaodb.se/faq.html)。

| 工具 | 做什么 |
|---|---|
| `gtex_calculate_eqtl` | 在指定组织中计算一对基因–变异的 eQTL（含不显著结果） |
| `gtex_dataset_info` | 列出 GTEx 数据集版本（GENCODE、基因组、dbSNP、样本数） |
| `gtex_eqtl_genes` | 列出某组织中至少有一个显著 cis-eQTL 的基因 |
| `gtex_expression_summary` | 汇总一个基因在各 GTEx 组织中的表达 |
| `gtex_gene_expression` | 取样本级（非中位）标准化表达 |
| `gtex_median_expression` | 取基因 × 组织的中位 TPM |
| `gtex_multi_tissue_eqtls` | 取 METASOFT 多组织 eQTL 元分析 |
| `gtex_resolve_genes` | 把基因符号或 Ensembl ID 解析为带版本的 GENCODE ID |
| `gtex_sample_info` | 取 GTEx 分析样本与供体元数据 |
| `gtex_single_tissue_eqtls` | 取预计算的显著单组织 eQTL |
| `gtex_tissue_sites` | 列出某数据集的组织位点（gtex_v8 约 54 个） |
| `gtex_top_expressed_genes` | 按中位 TPM 列出某组织表达最高的基因 |
| `panglaodb_cell_types_for_gene` | 查某基因在 PanglaoDB 中作为标记的细胞类型 |
| `panglaodb_marker_genes` | 过滤 PanglaoDB 细胞类型标记表快照 |
| `panglaodb_options` | 枚举 PanglaoDB 标记表中可用于过滤的取值 |

### 基因与本体

<a id="genes-ontologies"></a>

通过 MyGene.info、UniProt、OLS、QuickGO、Reactome 和 KEGG 解析基因与蛋白标识符，浏览生物本体、功能注释和通路。

来源：[MyGene.info](https://docs.mygene.info/en/latest/)、[UniProt](https://www.uniprot.org/help/api_retrieve_entries)、[OLS](https://www.ebi.ac.uk/ols4/)、[QuickGO](https://www.ebi.ac.uk/QuickGO/api/index.html)、[Reactome](https://reactome.org/AnalysisService)、[KEGG API and usage conditions](https://www.kegg.jp/kegg/rest/keggapi.html)。

| 工具 | 做什么 |
|---|---|
| `get_go_annotations` | 按 UniProt 登录号取 QuickGO 基因本体注释（有界页） |
| `get_kegg_entries` | 按 KEGG 标识取基因、通路、化合物等条目（学术用途） |
| `get_ontology_term` | 按本体 id 与 CURIE/IRI 取 OLS4 术语 |
| `get_uniprot_entries` | 按最多 50 个登录号批量取 UniProtKB 记录 |
| `link_kegg_ids` | 在 KEGG 数据库之间交叉引用或转换外部标识 |
| `list_ontologies` | 列出 OLS4 中的本体 |
| `map_reactome_pathways` | 把基因符号或 UniProt 登录号映射到 Reactome 通路 |
| `query_genes` | 通过 MyGene.info 批量解析基因符号或标识符 |
| `search_kegg` | 在 KEGG 标识与名称字段中做子串搜索（学术用途） |
| `search_ontology_terms` | 搜索 OLS4 术语标签与同义词 |

### 基因组

<a id="genomes"></a>

查询 Ensembl 基因组注释、同源关系、序列和变异，以及 UCSC 基因组组装和轨道。坐标规则取决于所选数据源。

来源：[Ensembl REST](https://rest.ensembl.org/)、[UCSC Genome Browser API](https://genome.ucsc.edu/goldenPath/help/api.html)。

| 工具 | 做什么 |
|---|---|
| `ensembl_homology` | 取一个基因的 Ensembl Compara 同源/旁系（无比对） |
| `ensembl_lookup` | 查找一个 Ensembl 基因、转录本或蛋白 |
| `ensembl_overlap_region` | 列出与基因组区间重叠的 Ensembl 特征 |
| `ensembl_sequence` | 从 Ensembl 取序列 |
| `ensembl_vep_variant` | 用 Ensembl VEP 预测变异后果 |
| `ensembl_xrefs` | 列出一个 Ensembl 稳定 ID 的外部交叉引用 |
| `ucsc_chrom_sizes` | 列出某 UCSC 组装的染色体/contig 名称与长度 |
| `ucsc_conservation` | 汇总某 UCSC wiggle/bigWig 轨道的逐碱基保守性 |
| `ucsc_list_tracks` | 列出某 UCSC 组装的叶轨道 |
| `ucsc_tfbs_clusters` | 取与区间重叠的 ENCODE 转录因子结合位点簇 |
| `ucsc_track_data` | 取任意 UCSC 轨道在某区间的原始行 |

### 人类遗传学

<a id="human-genetics"></a>

查询 GWAS Catalog 关联、eQTL Catalogue 数据集及指定区域的汇总统计，以及公开 PheWeb 门户。

来源：[GWAS Catalog](https://www.ebi.ac.uk/gwas/docs/api)、[eQTL Catalogue](https://www.ebi.ac.uk/eqtl/Data_access/)、[PheWeb](https://github.com/statgen/pheweb)。

| 工具 | 做什么 |
|---|---|
| `eqtl_associations` | 用官方元数据与 tabix 字节范围读取 eQTL Catalogue 汇总统计 |
| `eqtl_list_datasets` | 列出 eQTL Catalogue 数据集（研究 × 组织 × 定量方法） |
| `gwas_associations_for_gene` | 列出映射到某 HGNC 基因的 GWAS Catalog 关联 |
| `gwas_associations_for_trait` | 列出注释到某 EFO/MONDO/HP 性状的 GWAS 关联 |
| `gwas_associations_for_variant` | 列出某个 dbSNP rsID 的 GWAS 关联 |
| `gwas_get_study` | 按 GCST 登录号取一项 GWAS Catalog 研究 |
| `gwas_get_variant` | 按 rsID 取 GWAS Catalog 变异记录（GRCh38） |
| `gwas_search_studies` | 按 EFO、性状标签或 PubMed id 搜索 GWAS 研究 |
| `gwas_search_traits` | 按标签子串搜索 GWAS Catalog 性状 |
| `phewas_finngen_gene` | FinnGen R12 基因区 PheWAS（每个表型区内最显著变异） |
| `phewas_instances` | 列出本域可查询的公开 PheWeb 门户 |
| `phewas_list_phenotypes` | 列出 PheWeb 实例发布的疾病终点（目前 FinnGen R12） |
| `phewas_search_phenotypes` | 按自由文本搜索 PheWeb 表型自动补全 |
| `phewas_variant` | 对一个变异做针对门户全部表型的 PheWAS |

### 文献

<a id="literature"></a>

通过 OpenAlex 和 arXiv 检索学术文献，获取出版元数据和可用的访问链接。

来源：[OpenAlex](https://docs.openalex.org/)、[arXiv API](https://info.arxiv.org/help/api/user-manual.html)、[arXiv API usage terms](https://info.arxiv.org/help/api/tou.html)。

| 工具 | 做什么 |
|---|---|
| `openalex_search_works` | 按文本、年份、类型、期刊或开放获取状态搜索 OpenAlex 作品 |
| `openalex_get_work` | 按 W-id、URL 或 DOI 取一篇 OpenAlex 作品 |
| `openalex_get_author` | 按 A-id、URL 或 ORCID 取作者主页（可选代表作） |
| `openalex_search_authors` | 按姓名搜索 OpenAlex 作者 |
| `openalex_citations` | 列出引用某作品的文献（入边引用图） |
| `openalex_references` | 列出某作品引用的文献 |
| `openalex_venue_info` | 按 S-id、ISSN、URL 或名称查找期刊/仓储 |
| `arxiv_search` | 通过官方 Atom API 搜索 arXiv 预印本 |
| `arxiv_get_papers` | 按标识符批量取 arXiv 元数据与摘要 |

### 组学归档

<a id="omics-archives"></a>

在 GEO、ArrayExpress、MetaboLights、MGnify 和 PRIDE Archive 中查找实验、研究及数据文件引用。

来源：[NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/info/geo_paccess.html)、[ArrayExpress](https://www.ebi.ac.uk/biostudies/arrayexpress/help)、[MetaboLights](https://www.ebi.ac.uk/metabolights/)、[MGnify](https://www.ebi.ac.uk/metagenomics/)、[PRIDE](https://www.ebi.ac.uk/pride/)。

| 工具 | 做什么 |
|---|---|
| `arrayexpress_get_experiment` | 按登录号取一项 ArrayExpress/BioStudies 功能基因组实验 |
| `arrayexpress_get_experiment_files` | 列出实验声明的文件及 FTP/HTTP 基址（不下载内容） |
| `arrayexpress_get_experiment_samples` | 把 MAGE-TAB SDRF 解析为逐样本行 |
| `arrayexpress_search_experiments` | 通过 BioStudies 搜索 ArrayExpress 实验 |
| `geo_get_series` | 取 NCBI GEO 系列（GSE）元数据，含样本 |
| `geo_search_series` | 搜索 GEO DataSets 并返回有界摘要页 |
| `metabolights_get_studies` | 取公开 MetaboLights 研究（MTBLS）的 ISA 投影 |
| `metabolights_get_study_files` | 列出公开 MetaboLights 研究的文件 |
| `metabolights_list_studies` | 列出公开 MetaboLights 研究登录号 |
| `metabolights_search_data_files` | 在研究的 FILES 树中搜索数据文件 |
| `mgnify_get_studies` | 取 MGnify 宏基因组研究（MGYS） |
| `mgnify_get_study_analyses` | 列出一项 MGnify 研究的分析 |
| `mgnify_search_studies` | 搜索 MGnify 研究 |
| `pride_find_projects_for_protein` | 按蛋白（多为 UniProt）查找 PRIDE 项目 |
| `pride_get_projects` | 按 PXD/PAD/PRD 取 PRIDE 项目元数据 |
| `pride_search_project_proteins` | 列出亲和蛋白质组项目中的蛋白证据行 |
| `pride_search_projects` | 搜索 PRIDE Archive 蛋白质组项目 |

### 蛋白注释

<a id="protein-annotation"></a>

查询 InterPro/Pfam 蛋白结构域与特征、Human Protein Atlas 组织及细胞注释，以及 STRING 蛋白关联。

来源：[InterPro](https://www.ebi.ac.uk/interpro/)、[Human Protein Atlas](https://www.proteinatlas.org/about/help/dataaccess)、[STRING](https://string-db.org/help/api/)。

| 工具 | 做什么 |
|---|---|
| `get_domain_architecture` | 取 UniProt 蛋白的 InterPro 结构域架构 |
| `get_interpro_entry` | 取一个 InterPro 条目或 Pfam 家族 |
| `get_pfam_clan` | 取一个 Pfam clan（InterPro set） |
| `get_pfam_family_proteins` | 列出匹配某 Pfam 家族的 UniProt 蛋白 |
| `get_pfam_family_proteomes` | 报告含某 Pfam 家族的 UniProt 蛋白质组 |
| `get_protein_atlas_gene` | 取 Human Protein Atlas 基因记录 |
| `get_string_best_similarity_hits` | 把基因映射到 STRING 后取最佳 Smith–Waterman 命中 |
| `get_string_network` | 取 STRING v12.0 互作网络 |
| `get_string_similarity_scores` | 取基因之间的 Smith–Waterman bitscore |
| `map_string_ids` | 把基因符号、同义词或 UniProt 登录号映射为 STRING ID |
| `search_interpro_entries` | 按关键词搜索 InterPro 或成员数据库 |
| `search_pfam_clans` | 按关键词搜索 Pfam clan |
| `search_protein_atlas` | 按选定列搜索 Human Protein Atlas |

### PubMed

<a id="pubmed"></a>

检索生物医学文献，获取 PubMed 记录和相关文章、转换文献标识符，并通过 NCBI 和 Europe PMC 查询可用的开放全文及访问元数据。

来源：[PubMed](https://pubmed.ncbi.nlm.nih.gov/about/)、[NCBI E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25501/)、[Europe PMC](https://europepmc.org/RestfulWebService)。

| 工具 | 做什么 |
|---|---|
| `search_articles` | 用 Entrez 查询检索 PubMed，返回 PMID、总数和有界页 |
| `get_article_metadata` | 取最多 200 个 PMID 的题录、标识符和摘要（不是全文） |
| `convert_article_ids` | 用 PMC ID Converter 在 PMID / PMCID / DOI 之间转换 |
| `find_related_articles` | 用 ELink 查找相关文献、PMC、基因、蛋白或核酸 |
| `lookup_article_by_citation` | 用 ECitMatch 把书目引文匹配到 PMID |
| `get_full_text_article` | 从 Europe PMC 取开放获取全文 XML（最多 5 个 PMCID） |
| `get_copyright_status` | 报告元数据、可访问全文和已声明许可（OA 标志不是再利用授权） |

### 调控

<a id="regulation"></a>

查找 ENCODE 实验与调控数据、JASPAR 转录因子基序，以及 UniBind 结合位点证据。

来源：[ENCODE](https://www.encodeproject.org/help/rest-api/)、[JASPAR](https://jaspar.elixir.no/api/overview)、[UniBind](https://unibind.uio.no/api/overview)。

| 工具 | 做什么 |
|---|---|
| `encode_search_experiments` | 按测定、靶点、生物样本等搜索 ENCODE 实验 |
| `encode_search_biosamples` | 搜索 ENCODE 生物样本（细胞系、组织、原代细胞） |
| `encode_list_files` | 列出 ENCODE 数据文件（格式、输出类型、组装） |
| `encode_get_experiment` | 按 ENCSR 登录号取一项实验 |
| `encode_get_file` | 按 ENCFF 登录号取一个文件记录 |
| `encode_get_biosample` | 按 ENCBS 登录号取一个生物样本 |
| `jaspar_get_matrix` | 按版本化矩阵 id 取 JASPAR 转录因子谱（含 PFM 与 logo） |
| `jaspar_matrix_versions` | 列出某 JASPAR 基础矩阵 id 的已发布版本 |
| `jaspar_list_matrices` | 列出 JASPAR TF 结合谱（可按集合过滤） |
| `jaspar_list_species` | 列出有 JASPAR 谱的物种 |
| `jaspar_list_taxa` | 列出 JASPAR 分类群（脊椎、植物、昆虫等） |
| `jaspar_list_collections` | 列出 JASPAR 集合（CORE 为非冗余精选集） |
| `jaspar_list_releases` | 列出 JASPAR 数据库发行版 |
| `unibind_search_tfbs` | 搜索带直接 TF–DNA 预测的 UniBind ChIP-seq 数据集 |
| `unibind_get_dataset` | 按 tf_id 取一个 UniBind 数据集 |
| `unibind_tfbs_in_region` | 返回与基因组区间重叠的 UniBind 2021 结合位点 |

### 研究资源

<a id="research-resources"></a>

检索 Antibody Registry 的抗体记录与 RRID，并通过 Grants.gov 查找资助机会。

来源：[Antibody Registry](https://www.antibodyregistry.org/)、[Grants.gov API](https://www.grants.gov/api/api-guide)。

| 工具 | 做什么 |
|---|---|
| `search_antibodies` | 按名称、靶点、货号或克隆搜索 Antibody Registry |
| `get_antibody` | 按登录号或 RRID 取抗体记录 |
| `find_antibodies_by_catalog` | 按厂商货号精确匹配抗体记录 |
| `get_antibody_registry_stats` | 取 Antibody Registry 规模与更新日期 |
| `search_grants` | 搜索 Grants.gov 资助机会 |

### RNA

<a id="rna"></a>

浏览 Rfam RNA 家族、注释、序列比对与协方差模型，或提交序列检索。

来源：[Rfam API](https://docs.rfam.org/en/latest/api.html)。

| 工具 | 做什么 |
|---|---|
| `accession_to_id` | 把 Rfam 登录号（RF00001）转成家族 id |
| `get_covariance_model` | 下载 Rfam 家族的 Infernal 协方差模型 |
| `get_family` | 按登录号或家族 id 取 Rfam 家族元数据 |
| `get_seed_alignment` | 下载 Rfam SEED 比对 |
| `get_sequence_regions` | 列出家族 FULL 比对中的序列区间（有界页） |
| `get_structure_mapping` | 取家族到 PDB 残基的映射 |
| `get_tree` | 下载 SEED 系统发生树（NHX/Newick） |
| `id_to_accession` | 把 Rfam 家族 id 转成登录号 |
| `search_sequence` | 把一条 DNA/RNA 序列提交到 Rfam 协方差模型库检索 |

### 结构与相互作用

<a id="structures-interactions"></a>

查询 RCSB PDB 结构、AlphaFold 预测、EMDB 密度图、Complex Portal 复合物和 IntAct 分子相互作用。

来源：[RCSB PDB](https://www.rcsb.org/)、[AlphaFold DB](https://alphafold.ebi.ac.uk/)、[EMDB](https://www.ebi.ac.uk/emdb/)、[Complex Portal](https://www.ebi.ac.uk/complexportal/)、[IntAct](https://www.ebi.ac.uk/intact/)。

| 工具 | 做什么 |
|---|---|
| `alphafold_check_coverage` | 检查最多 40 个 UniProt 登录号是否有 AlphaFold DB 覆盖 |
| `alphafold_get_prediction` | 取一个 UniProt 登录号的 AlphaFold 预测结构元数据 |
| `complexportal_get_complexes` | 按 CPX 登录号取 Complex Portal 复合物 |
| `complexportal_search_by_participant` | 按参与者登录号（UniProt/ChEBI/RNAcentral）搜索复合物 |
| `emdb_get_entries` | 取最多 25 个 EMDB 电镜条目的元数据 |
| `emdb_get_entry_section` | 取 EMDB 条目的详细分区（文献、map、样品等） |
| `emdb_get_validation` | 取 EMDB 验证指标（Q-score、FSC 分辨率等） |
| `emdb_search_entries` | 用 Solr/Lucene 查询搜索 EMDB |
| `intact_build_network` | 围绕 UniProt 种子构建深度为 1 的 IntAct 二体互作网络 |
| `intact_fetch_interactions` | 按 UniProt、基因符号或 MIQL 搜索 IntAct 互作 |
| `intact_get_interaction_details` | 按 EBI- 登录号取一条互作的策展细节 |
| `intact_get_interactor` | 把 UniProt、基因符号或 IntAct AC 解析为互作体记录 |
| `pdb_get_entities` | 取一个 PDB 条目的聚合物实体元数据 |
| `pdb_get_ligands` | 列出 PDB 条目中结合的非聚合物配体 |
| `pdb_get_structures` | 取最多 25 个 PDB ID 的条目级摘要 |
| `pdb_search_structures` | 用 Search API v2 搜索 RCSB PDB 条目 |

### 变异

<a id="variants"></a>

查询 CADD 变异评分、gnomAD 群体频率、ClinVar 解读和 dbSNP 记录。

来源：[CADD API and usage conditions](https://cadd.gs.washington.edu/api)、[gnomAD](https://gnomad.broadinstitute.org/)、[ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/)、[dbSNP](https://www.ncbi.nlm.nih.gov/snp/)。

| 工具 | 做什么 |
|---|---|
| `cadd_position_scores` | 返回一个核基因组位点上所有可能 SNV 的 CADD 分数 |
| `cadd_range_scores` | 返回最多 100 bp 窗口内每个 SNV 的 CADD 分数 |
| `cadd_variant_score` | 返回一个核基因组 SNV 的 CADD raw 与 PHRED 分数 |
| `get_variant` | 按 chrom-pos-ref-alt 查 gnomAD 短变异的群体等位基因计数 |
| `search_variants` | 按 rsID、变异 ID 或前缀搜索 gnomAD 变异 |
| `gene_variants` | 列出一个基因中的 gnomAD 短变异 |
| `gene_constraint` | 取 gnomAD 基因约束指标（pLI、o/e、z） |
| `region_variants` | 列出最多 1 Mb 核基因组窗口中的 gnomAD 短变异 |
| `liftover_variant` | 用 gnomAD liftover 表在 GRCh37 与 GRCh38 之间映射变异 |
| `clinvar_variants` | 列出 gnomAD 镜像的基因内 ClinVar 变异 |
| `structural_variants` | 列出与基因重叠的 gnomAD 结构变异 |
| `get_structural_variant` | 按发行版标识符取一个 gnomAD 结构变异 |
| `mitochondrial_variants` | 列出 MT 基因或 chrM 窗口中的 gnomAD 线粒体变异 |
| `clinvar_search` | 搜索 NCBI ClinVar 并返回种系/体细胞分类 |
| `clinvar_get_records` | 按最多 50 个 VCV/RCV 或变异 ID 取 ClinVar 记录 |
| `clinvar_variant_by_rsid` | 按 dbSNP rsID 取关联的 ClinVar 变异记录 |
| `dbsnp_get_rsids` | 取最多 20 个 rsID 的 RefSNP 记录（坐标、等位基因、频率） |
| `dbsnp_search_by_region` | 列出基因组窗口中的 dbSNP rsID |

### ZINC

<a id="zinc"></a>

按 ZINC 标识符查找可购买化合物，通过 SmallWorld 检索相似分子，并查看三维分区元数据与下载引用。

来源：[ZINC / CartBlanche22](https://cartblanche22.docking.org/)、[SmallWorld API](https://wiki.docking.org/index.php?title=How_to_use_SmallWorld_API)。

| 工具 | 做什么 |
|---|---|
| `zinc_search_by_id` | 按 ZINC 标识符查找可购买化合物 |
| `zinc_search_by_smiles` | 在公开 SmallWorld ZINC20 在售索引上按 SMILES 搜索相似分子 |
| `zinc_search_by_supplier` | 把厂商货号解析为 ZINC 物质 |
| `zinc_get_3d` | 定位对接可用的 3D 构象及 tranche 下载引用 |
| `zinc_random_sample` | 抽取可购买 ZINC22 化合物的随机样本 |

## 接下来

- [技能](Skills-zh) — 34 个内置工作流、自定义 MCP、插件
- [配置](Configuration-zh) — 凭据与连接
- [快速开始](Getting-Started-zh) — 安装与演示
