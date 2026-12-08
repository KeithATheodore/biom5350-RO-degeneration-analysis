Comparative Transcriptomic Analysis of Genetic and Experimentally Induced Retinal Degeneration in Retinal Organoids

Author: Keith Theodore

Course: BIOM5350

Final Project Fall 2026

1. Overview

This project investigates the shared transcriptional changes between retinal organoids (ROs) that have a genetic variant in the RPGRIP1 gene and ROs that have been experimentally induced with retinal degeneration. Here, two publicly available RNA-seq datasets were analyzed:

RPGRIP1 dataset: Genetic retinal degeneration associated with variants in the RPGRIP1, which encodes a connecting cilium protein essential for normal photoreceptor cell development and maintenance.

HBEGF-TNF dataset: Retinal degeneration induced through the addition of HBEGF and TNF, resulting in photoreceptor degeneration, glial pathologies, dyslamination, and scar formation. 

The objective of this project is to explore the shared transcriptional changes between the genetic retinal disease and the experimentally induced retinal degeneration. This information could potentially aid in the identification of therapeutic targets that could be beneficial across a variety of retinal diseases.

---

2. Data Sources

RPGRIP1 dataset

Publication: Loi TH, Cheng A, Kim HJ, Fernando M et al. Connecting cilium, stress response, and proteostasis abnormalities inform variant and therapy assessment in RPGRIP1 retinal organoids. Stem Cell Reports 2025 Dec 9;20(12):102717. PMID: 41270749

Geo accession: GSE293982

Link to raw gene count file: [https://ftp.ncbi.nlm.nih.gov/geo/series/GSE293nnn/GSE293982/suppl/GSE293982_dedup_countTable_geneName.tsv.gz](https://ftp.ncbi.nlm.nih.gov/geo/series/GSE293nnn/GSE293982/suppl/GSE293982%5Fdedup%5FcountTable%5FgeneName%2Etsv%2Egz) 

Samples used: DD210 Control1 and LCA1 retinal organoids. 

HBEGF-TNF dataset

Publication: Völkner M, Wagner F, Steinheuer LM, Carido M et al. HBEGF-TNF induce a complex outer retinal pathology with photoreceptor cell extrusion in human organoids. Nat Commun 2022 Oct 19;13(1):6183. PMID: 36261438

Geo accession: GSE146641

Link to raw gene count file: [https://ftp.ncbi.nlm.nih.gov/geo/series/GSE146nnn/GSE146641/suppl/GSE146641_RAW.tar](https://ftp.ncbi.nlm.nih.gov/geo/series/GSE146nnn/GSE146641/suppl/GSE146641%5FRAW%2Etar) 

Samples used: D210 Ctrls and D210 HTs

The original raw files are located in 1) RawData folder.

The merged file associated with the HBEGF-TNF dataset is located in 2) DESeq2 folder.

---

3. Repository structure

├── 1) RawData/ - Original RNA-seq count files.

├── 2) DESeq2/ - Data preparation, expression analysis, PCA, volcano plots.

├── 3) Annotation/ - Conversion of Ensembl IDs to gene symbols for the HBEGF-TNF dataset.

├── 4) Comparison/ - Comparative gene expression analysis, scatter plots and correlation analysis.

├── 5) WebGestalt/ - Gene lists, reference background and ontology analysis results.

├── 6) AI Usage/ - AI conversation history and implementation plan.

├── 7) The Write-up

└── README.md

---

4. Analysis Pipeline

The analysis was performed in the following order:

1. Raw gene count preparation and sample selection. Merging of all 12 files associated with the HBEGF-TNF dataset. 
2. Low-count filtering, variance stabilizing transformation, PCA and differential gene expression analysis using DESeq2.
   1. Adjusted p-value &lt; 0.05
3. Gene annotation using org.Hs.eg.db and AnnotationDbi, in addition to the removal of ambiguous gene mappings.
4. Comparative analysis of significant transcriptional changes between the two datasets using gene symbols as the join key.
5. Visualization of log2 fold changes using scatter plot and assessment of correlation.
6. Identification of shared significant upregulated and downregulated genes.
7. Gene ontology analysis using WebGestalt.

---

5. Software and dependencies

Analysis was performed using R within Jupyter notebooks on CoCalc.

The packages used are as follows:

- tidyverse

- DESeq2

- ggplot2

- org.Hs.eg.db

- AnnotationDbi

All packages and software version are documented in each notebook using sessionInfo()

- Ontology Analysis - https://www.webgestalt.org/

---

6. Statistical and analytical criteria

| Parameter | Criteria |
|---|---|
| RPGRIP1 low-count filtering | ≥10 reads in ≥3 samples |
| HBEGF low-count filtering | ≥10 reads in ≥6 samples |
| DESeq2 design | `~ condition` |
| Multiple testing correction | Benjamini–Hochberg |
| Significance threshold | Adjusted p-value < 0.05 |
| Ambiguous gene annotations | Excluded from comparison |
| Shared significant genes | Significant in both studies |
| Enrichment method | Over-representation analysis |
| Enrichment background | Uniquely matched genes with valid adjusted p-values in both studies |

---

7. Reproducing the Analysis 

To reproduce the analysis, clone or download this repository and ensure that all required R packages are installed.

Execute the R Jupyter notebooks in the following order:

1. DESeq2
2. Annotation
3. Comparison
4. WebGestalt

Run all code blocks within each notebook sequentially. Ensure that the required input files are accessible from the corresponding working directory before executing each notebook.

For the ontology analysis, upload the shared upregulated and downregulated gene lists separately to WebGestalt, using the generated background gene list as the custom reference set.

### Data availability

All raw RNA-seq count files required for the analysis are included in the `1) RawData/` folder of this repository. Copies of these files are also available in `~/P00_Final_Project_Data` on CoCalc.

No manual relocation of the data is required after cloning the repository. The notebooks use relative file paths and should be executed from their respective directories.

### Display items of merit

**Figure 1: Comparative gene expression scatter plot**

Generated by the comparative analysis notebook and saved as:

`4) Comparison/Comparative_gene_expression_scatter.png`

**Figure 2: Gene ontology enrichment analysis**

The WebGestalt reports for the shared upregulated and downregulated genes are located at:

- `5) WebGestalt/WebGestalt - Upregulated Genes/Report_wg_result1795985678.html`
- `5) WebGestalt/WebGestalt - Downregulated Genes/Report_wg_result1795985614.html`

The corresponding weighted set cover enrichment results are located at:

- `5) WebGestalt/WebGestalt - Upregulated Genes/enriched_geneset_wsc_topsets_wg_result1795985678.txt`
- `5) WebGestalt/WebGestalt - Downregulated Genes/enriched_geneset_wsc_topsets_wg_result1795985614.txt`

The input files for reproducing the WebGestalt analysis are generated by `5) WebGestalt/WebGestalt_DataOrganization.ipynb`:

- `Shared_upregulated_genes.txt`
- `Shared_downregulated_genes.txt`
- `Background_genes.txt`

The enrichment analysis is performed manually using the WebGestalt website.

---

8. AI disclosure

AI was used for the purpose of code development, debugging and methodological discussions. Once the two datasets were verified, a plan was given to AI outlining the steps of the analysis pipeline. At each step of the pipeline, a user-generated outline detailing the desired analytical approach and code requirements was provided to AI. 

AI was also used to troubleshoot technical issues, such as the replacement of biomaRt with org.Hs.eg.db following repeated Ensembl connection failures. 

The entire AI conversation history, along with an implementation plan developed with AI assistance can be located in the 6) AI Usage folder. 

