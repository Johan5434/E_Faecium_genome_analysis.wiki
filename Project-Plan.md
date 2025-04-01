| Table of contents           |
|-----------------------------|
| 1. Goals of the project     |
| 2. Article summary          |
| 3. Overview of work sessions|
| 4. Softwares     |

## 1. Goal of the project 
The goal of the project is to replicate the study performed by Zhang et al. (2017)  in their research on vancomycin-resistant Enterococcus faecium using RNA-seq and Tn-seq. 


## 2. Article summary 
**Paper I: RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum**

In this study, Zhang et al. investigate the genetic mechanisms that enable **Enterococcus faecium**, a gut commensal and emerging multidrug-resistant pathogen, to survive and proliferate in human blood. The authors performed a genome assembly using a combination of PacBio, Illumina, and Nanopore sequencing technologies and applied **RNA-seq** to compare gene expression profiles between growth in rich medium and human serum. Additionally, **Tn-seq** was employed to identify genes essential for fitness in serum, revealing that pathways involved in nucleotide biosynthesis and carbohydrate uptake play crucial roles in the pathogen's survival. The study provides insights into the molecular determinants of **E. faecium** virulence and suggests potential targets for novel antimicrobial strategies.

## 3. Overview of work sessions 

| Date   | Time | Activity                    |
|--------|------|-----------------------------|
| 28/3   | 4 h  | Compulsory Seminar         |
| 01/4   | 4 h  | Compulsory GitHub          |
| 03/4   | 4 h  | Project plan               |
| 07/4   | 4 h  | Genome assembly            |
| 10/4   | 4 h  | Genome assembly            |
| 25/4   | 4 h  | Annotation                 |
| 05/5   | 4 h  | Annotation                 |
| 28/4   | 4 h  | Comparative genomics       |
| 02/5   | 4 h  | RNA-trimming               |
| 14/5   | 4 h  | Read counting              |
| 15/5   | 4 h  | Read counting              |
| 20/5   | 4 h  | DE analysis                |
| 23/5   | 4 h  | Wiki                       |
| 28/5   | 4 h  | Presentation               |
| 30/6   | 4 h  | Project presentations      |

# Data Management Plan and Directory Structure

This is an example of how to organize your project data and metadata for reproducible analyses. The directory structure separates code, data, and documentation, and follows clear naming conventions.

## Directory Structure

.
├── analyses  
│   ├── 01_preprocessing  
│   ├── 02_genome_assembly  
│   └── 03_structural_annotation  
├── code  
│   ├── preprocessing_scripts  
│   ├── assembly_scripts  
│   ├── annotation_scripts  
│   ├── differential_expression_scripts  
│   └── various_other_scripts  
├── data  
│   ├── metadata  
│   │   └── sample_information.csv  
│   ├── raw_data  
│   │   ├── Illumina  
│   │   │   ├── 20240323_SRRXXXX_WGS_illumina.fastq.gz  
│   │   │   └── ...  
│   │   ├── Nanopore  
│   │   │   └── E745_all.fasta.gz  
│   │   └── PacBio  
│   │       └── m131023_233432_...subreads.fastq.gz  
│   └── preprocessed_data  
│       ├── trimmed_data  
│       │   └── 20240323_SRRXXXX_trimmed_WGS_illumina.fastq.gz  
│       └── quality_checked  
├── documents  
│   └── project_plan.md  
├── folders_structure.txt  
└── README.md

## 4. Softwares
* **GitHub** For version control and documentation of project development.
* **FastQC** To quickly check the quality of raw sequence data before further analysis.
* **Trimmomatic** To trim adapter sequences and low-quality bases from RNA sequences. 
* **Flye** For de novo assembly of genome data from long-read technologies (PacBio/Nanopore). 
* **Prokka**  For rapid and automated genome annotation.
* **FeatureCounts** To count reads per gene from mapped RNA sequences.
* **DESeq2** To perform differential expression analysis and identify significant changes in gene expression.




