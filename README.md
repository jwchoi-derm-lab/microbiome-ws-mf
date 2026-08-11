# 🦠 Skin Microbiome in Mycosis Fungoides Using Public Shotgun Metagenomic Data

![GitHub repo size](https://img.shields.io/github/repo-size/jwchoi-derm-lab/mf-shotgun-microbiome)
![GitHub last commit](https://img.shields.io/github/last-commit/jwchoi-derm-lab/mf-shotgun-microbiome)
![GitHub issues](https://img.shields.io/github/issues/jwchoi-derm-lab/mf-shotgun-microbiome)

A comprehensive bioinformatics investigation of the skin microbiome in mycosis fungoides (MF) through systematic re-analysis of publicly available shotgun metagenomic sequencing datasets from the NCBI Sequence Read Archive (SRA). This project integrates standardized taxonomic profiling, diversity analyses, and functional characterization to identify microbial signatures associated with MF.

---

# 📖 Background & Rationale

Mycosis fungoides (MF), the most common subtype of cutaneous T-cell lymphoma, is a chronic malignancy characterized by complex interactions between malignant T cells, the skin barrier, and the local immune microenvironment.

Recent studies have suggested that the skin microbiome may contribute to disease progression through persistent inflammation, immune modulation, and microbial-host interactions. However, most published microbiome studies in MF have relied on small cohorts or 16S rRNA sequencing, limiting taxonomic resolution and cross-study reproducibility.

Meanwhile, multiple publicly available shotgun metagenomic datasets have become available through the NCBI Sequence Read Archive (SRA), providing an opportunity to perform a standardized, large-scale meta-analysis using a unified bioinformatics pipeline. This project aims to integrate these datasets to establish a comprehensive microbial landscape of mycosis fungoides.

---

# 🎯 Research Objectives

The primary goal of this project is to comprehensively characterize the skin microbiome associated with mycosis fungoides using publicly available shotgun metagenomic sequencing data.

### Identify Microbial Signatures

Perform standardized taxonomic profiling to identify bacterial, fungal, viral, and archaeal communities associated with MF lesions.

### Characterize Microbial Diversity

Compare alpha diversity, beta diversity, and community composition between patients with MF and healthy controls across multiple independent studies.

### Identify Differentially Abundant Microorganisms

Detect microbial taxa consistently enriched or depleted in MF using unified statistical analyses across datasets.

### Explore Functional Profiles

Investigate microbial functional pathways and metabolic potential to better understand the possible roles of microorganisms in MF pathogenesis.

---

# 🔬 Study Design & Methodology

## 1. Data Collection

The study utilizes publicly available shotgun metagenomic sequencing datasets deposited in the NCBI Sequence Read Archive (SRA).

**Data sources**

- NCBI Sequence Read Archive (SRA)
- Publicly available shotgun metagenomic studies
- Mycosis fungoides skin samples
- Healthy control skin samples

---

## 2. Bioinformatics Pipeline

A standardized computational workflow is applied to all datasets to minimize technical variation between studies.

**Pipeline overview**

- Download raw sequencing data from NCBI SRA
- Quality assessment and read trimming
- Removal of human host sequences
- Taxonomic profiling
- Reconstruction of metagenome-assembled genomes (MAGs)
- Alpha diversity analysis
- Beta diversity analysis
- Differential abundance analysis
- Functional pathway prediction
- Publication-quality visualization

### 2.1 Metagenomic Data Processing and Quality Control

Raw shotgun metagenomic sequencing reads were processed via a standardized pipeline to ensure data integrity and host decontamination. Sequence data derived from the Sequence Read Archive (SRA) were subjected to adapter trimming and low-quality base filtering (Phred score < 20). Given the cutaneous origin of our samples, rigorous host-depletion was performed by aligning reads against a reference human genome (hg38/GRCh38) using [aligner name]; only non-mapping (unmapped) reads were retained for subsequent metagenomic reconstruction and taxonomic profiling.

### 2.2 Taxonomic Profiling

To estimate the taxonomic composition of the skin microbiome, processed reads were profiled against a custom curated database using the Kraken2 taxonomic classification engine. Taxonomic abundances were normalized and summarized for comparative analysis across experimental conditions.

### 2.3 Reconstruction and Characterization of Metagenome-Assembled Genomes (MAGs)

To resolve the functional and genomic architecture of the skin microbiome, we employed a multi-kingdom approach to reconstruct MAGs.

**Bacterial MAGs**

De novo assembly was performed on quality-filtered reads using MEGAHIT. Contigs were binned based on tetranucleotide frequency and coverage statistics. MAG quality—specifically completeness and contamination—was assessed using the Genomic Unit Consistency (GUNC) framework to identify chimeric assemblies. High-quality MAGs were dereplicated at a 95% average nucleotide identity (ANI) threshold using dRep, and taxonomic classification was assigned using the Genome Taxonomy Database Toolkit (GTDB-Tk).

**Eukaryotic and Fungal MAGs**

A dedicated eukaryotic binning pipeline was implemented, incorporating EukCC for quality assessment and BUSCO for evaluating lineage-specific gene set completeness. Dereplicated eukaryotic MAGs underwent taxonomic classification and phylogenetic placement based on conserved markers.

**Viral and Phage Discovery**

Viral communities were explored via an in silico discovery pipeline using both reference-based and de novo detection methods. The search strategy leveraged specialized databases, including the Reference Viral Database (RVDB) and curated NCBI viral datasets, to detect diverse viral families, including Papillomaviridae (HPV), Polyomaviridae (HPyV), Herpesviridae (HHV), Anelloviridae, and Parvoviridae. Lineage-specific workflows were utilized to assess speciation, including genome rescue, read-mapping-based abundance estimation, and phylogenetic analysis of conserved open reading frames (ORFs) (e.g., L1 protein for HPV). Visual representations of viral genome integration and evolutionary trees were generated using iTOL.

---

# 🌟 Significance & Clinical Impact

This project provides one of the first standardized shotgun metagenomic meta-analyses of the skin microbiome in mycosis fungoides using publicly available sequencing datasets.

**Scientific Impact**

Establishes a reproducible framework for integrating shotgun metagenomic datasets across independent studies while minimizing methodological heterogeneity.

**Clinical Relevance**

Identifies microbial taxa potentially associated with disease pathogenesis, progression, and the cutaneous immune microenvironment in MF.

**Open Science**

Provides a transparent and reproducible bioinformatics workflow that enables researchers to validate findings, incorporate newly published datasets, and extend analyses to other inflammatory or neoplastic skin diseases.

---

**Principal Investigator:** Jeewoong Choi, MD, PhD  
Dermatologist & Microbiome Researcher
