# Genome Analysis
## Paper
[Multi-omics reveal the lifestyle of the acidophilic, mineral-oxidizing model species Leptospirillum ferriphilum T](https://aem.asm.org/content/84/3/e02091-17)
## Project plan
### Overview
#### Goals
Reproduce the work of the paper, and answer additional questions
- De novo assembly of long reads obtained by PacBio SMRT long-read sequencing
- Analysis of the functional omics, identification of genes for nitrogen fixation
- Differential expression analyses of cells grown in different cultures
- Comparison of genes with other species
- Identification of other sequences
#### Type of sample
Bacterial
#### Type of data
PacBio DNA long-read sequencing data, Illumina RNA paired end sequencing data, in fastq format
### Analyses and softwares
#### Basic
1. Genome assembly of PacBio reads
   - Canu ~ **11.5 hours**
2. Assembly quality assessment
   - Quast
   - MUMmerplot
3. Structural and functional annotation
   - Prokka
   - eggNOGmapper
4. Synteny comparison with a closely related genome
   - blast
5. RNA-seq reads preprocessing: trimming + quality check (before and after)
   - FastQC
   - Trimmomatic ~ **15min per file**
6. Mapping and counting RNA-seq reads, and analysing differential expression
   - BWA ~ **5 hours**
   - Htseq ~ **8 hours**
   - Deseq2
7. Biological interpretation of the results
   - IGV
   - Artemis
#### Extra
1. Assembly refinement and comparison with other software
2. Annotation refinement (verification and improvement)
3. Analysis of metabolic and other functional capabilities
4. Comparative genomics: comparison of genes in common with 1 or more species
5. Identification of other sequences within the genome (promoters, repeats, mobile elements, …)
6. Deeper analysis of the differential expression results: e.g. thorough evaluation of systems and genes that are differentially expressed, comparison with the results in the published paper
### Time frame
- 4/4 Project planning
- 4/12 Genome assembly and genome annotation
- 4/25 Comparative genomics
- 5/7 RNA mapping
- 5/27 Final deadline
### Data organization
```
genome_analysis/
├── analyses
│   ├── 01_genome_assembly
│   │   └── 01-lfts-pacbio
│   ├── 02_assembly_quality_assessment
│   │   ├── 01-quast
│   │   └── 02-mummer
│   ├── 03_genome_annotation
│   │   └── 01-prokka
│   ├── 04_rna_preprocessing
│   │   ├── 01-fastqc
│   │   ├── 02-trimmomatic
│   │   └── 03-fastqc
│   ├── 05_rna_mapping
│   │   └── 01_bwa
│   └── slurm-8422040.out
├── code
│   ├── bwa.sh
│   ├── canu.sh
│   ├── fastqc1.sh
│   ├── fastqc2.sh
│   ├── fastqc.sh
│   ├── prokka.sh
│   ├── quast.sh
│   ├── slurm-8607502.out
│   └── trimmometric.sh
├── data
│   ├── DNA_raw_data -> /proj/g2019003/nobackup/private/3_Christel_2017/DNA_raw_data
│   ├── reference -> /proj/g2019003/nobackup/private/3_Christel_2017/reference
│   ├── RNA_raw_data -> /proj/g2019003/nobackup/private/3_Christel_2017/RNA_raw_data
│   └── RNA_trimmed_reads -> /proj/g2019003/nobackup/private/3_Christel_2017/RNA_trimmed_reads
└── README.md
```
## Logs
### 4/4
- Draft preliminary project plan
- Understand the data
- Create soft links to data in the project folders
- Genome assembly by Canu
  - input: ~/genome_analysis/data/DNA_raw_data/
  - output: ~/genome_analysis/analyses/01_genome_assembly/01-lfts-pacbio/
### 4/5
- Organize working directory
- Assembly quality check by Quast
  - input: ~/genome_analysis/analyses/01_genome_assembly/01-lfts-pacbio/lfts.contigs.fasta
  - reference: ~/genome_analysis/data/reference/OBMB01.fasta
  - output: ~/genome_analysis/analyses/02_assembly_quality_assessment/01-quast/
### 4/11
- Genome annotation by Prokka
   - input: ~/genome_analysis/analyses/01_genome_assembly/01-lfts-pacbio/lfts.contigs.fasta
   - output: ~/genome_analysis/analyses/03_genome_annotation/01-prokka/
- RNA-seq reads quality check before trimming by FastQC
   - input: ~/genome_analysis/data/RNA_raw_data/
   - output: ~/genome_analysis/analyses/04_rna_preprocessing/01-fastqc/
- RNA-seq trimming by Trimmomatic
   - input: ~/genome_analysis/data/RNA_raw_data/
   - output: ~/genome_analysis/analyses/04_rna_preprocessing/02-trimmomatic/
   - the trimlog file and trimming results files are too large, so remove them and use provided data instead
### 4/12
- Assembly quality check by MUMmer
  - input: ~/genome_analysis/analyses/01_genome_assembly/01-lfts-pacbio/lfts.contigs.fasta
  - reference: ~/genome_analysis/data/reference/OBMB01.fasta
  - output: ~/genome_analysis/analyses/02_assembly_quality_assessment/02-mummer/
- RNA-seq reads quality check after trimming by FastQC
   - input: ~/genome_analysis/data/RNA_trimmed_reads/
   - output: ~/genome_analysis/analyses/04_rna_preprocessing/03-fastqc/
### 4/24
- RNA mapping by BWA
   - input: ~/genome_analysis/data/RNA_trimmed_reads/
   - output: ~/genome_analysis/analyses/05_rna_mapping/01_bwa/
### 4/25
- Functional annotation by eggNOGmapper (online)
   - input: ~/genome_analysis/analyses/03_genome_annotation/01-prokka/lfts.gff
   - output: ~/genome_analysis/analyses/03_genome_annotation/02-emapper/lfts.faa.emapper.annotations
- Synteny comparison with closely related genome by blast \
   ~/genome_analysis/analyses/01_genome_assembly/01-lfts-pacbio/lfts.contigs.fasta \
   [Leptospirillum ferriphilum ML-04](https://www.ncbi.nlm.nih.gov/genome/11584?genome_assembly_id=173696) \
   [Leptospirillum ferriphilum YSK](https://www.ncbi.nlm.nih.gov/genome/11584?genome_assembly_id=59538)
### 5/2
- Discard half of bam files because of duplicates, around 3GB of one file
- Read counting by Htseq
   - input: ~/genome_analysis/analyses/05_rna_mapping/01_bwa/ \
   ~/genome_analysis/analyses/05_rna_mapping/02_htseq/lfts.gff
   - output: ~/genome_analysis/analyses/05_rna_mapping/02_htseq/