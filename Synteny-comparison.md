# Synteny comparison
## Method
[L. ferriphilum ML-04](https://www.ncbi.nlm.nih.gov/genome/11584?genome_assembly_id=173696) and [L. ferriphilum YSK](https://www.ncbi.nlm.nih.gov/genome/11584?genome_assembly_id=59538), two strains having complete genome were selected for comparison. Their sequences were downloaded and decompressed. [**BLAST**](https://www.ncbi.nlm.nih.gov/books/NBK279690/) was used to make a database of my assembly and then produce crunch files for [**ACT**](https://sanger-pathogens.github.io/Artemis/ACT/act-manual.pdf) to view comparison. \
Command:
```bash
makeblastdb -in lfts.fasta -out lfts -dbtype nucl
blastn -query ml04.fna -out lfts_ml04.crunch -db lfts -outfmt 6
blastn -query ysk.fna -out lfts_ysk.crunch -db lfts -outfmt 6
```
- -outfmt 6 is required for ACT
## Results and discussion
![ACT](https://github.com/yuanx749/genome_analysis/blob/master/res/act.png)
The sequence in the middle is my contigs.fasta. Considering the circular feature of the genome, the first contig aligns well with both ML-04 and YSK. The size of contig 1 is larger and a new region is presented.
