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
DNA sequencing data, RNA sequencing data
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
   - PhyloPhlan
5. RNA-seq reads preprocessing: trimming + quality check (before and after)
   - FastQC
   - Trimmomatic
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
genome_analysis
├── analyses
│   ├── 01_genome_assembly
│   ├── 02_assembly_quality_assessment
│   ├── genome_assembly
│   └── slurm-8422040.out
├── code
│   ├── pacbio_assembly.sh
│   ├── quast.sh
│   ├── slurm-8424434.out
│   ├── slurm-8428432.out
│   ├── slurm-8428497.out
│   └── slurm-8428526.out
├── data
│   ├── DNA_raw_data -> /proj/g2019003/nobackup/private/3_Christel_2017/DNA_raw_data
│   ├── reference -> /proj/g2019003/nobackup/private/3_Christel_2017/reference
│   ├── RNA_raw_data -> /proj/g2019003/nobackup/private/3_Christel_2017/RNA_raw_data
│   └── RNA_trimmed_reads -> /proj/g2019003/nobackup/private/3_Christel_2017/RNA_trimmed_reads
└── README.md
```