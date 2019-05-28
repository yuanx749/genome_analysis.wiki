# Genome annotation
## Method
[**Prokka**](https://github.com/tseemann/prokka), a pipeline for annotation of prokaryotic genomes was used to perform both structural and functional annotation. The output predicted protein sequence file was uploaded to [**EggNOGmapper**](http://eggnogdb.embl.de/#/app/emapper), a web server based on fast orthology prediction, for additional functional annotation. I also played around with **Maker2** on eukaryotes data from my classmate. The result was tricky so I decided not to use on my data.
### Prokka
Command:
```bash
prokka \
--outdir ~/genome_analysis/analyses/03_genome_annotation/01-prokka \
--prefix lfts \
--locustag LFTS \
--species ferriphilum \
--evalue 1e-9 \
--strain DSM14647 \
--gram negative \
--force \
~/genome_analysis/analyses/01_genome_assembly/01-lfts-pacbio/lfts.contigs.fasta
```
- --prefix: filename output prefix
- --locustag: locus tag prefix, to avoid randomly generated prefix
- --evalue: similarity e-value cut-off
- --gram: my sample is gram-negative bacteria
- --force: force overwriting existing output folder
## Results and discussion
The number of predicted genes and CDS are similar to the numbers from the paper. However, around half of my prediction are hypothetical proteins. The authors also used Prokka for annotation. Their construction of a **custom genus database** of related genomes when using Prokka could be the reason to produce only 521 hypothetical proteins.

|               | Project  | Paper |
| :-----------: |:--------:| :----:|
| no. of genes  | 2628     | 2541  |
| no. of CDS    | 2571     | 2486  |

EggNOGmapper predicted 1800 functional genes on contig 1. Result can be viewed in this link: http://eggnogdb.embl.de/#/app/emapper?jobname=MM_cr4caK.

