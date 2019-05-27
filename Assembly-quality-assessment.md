# Assembly quality assessment
## Method
To compare contig 1 of my assembly with the genome of the paper, [**QUAST**](http://quast.bioinf.spbau.ru/manual.html) was used to generate statistics report to evaluate the quality, and [**MUMmer**](http://mummer.sourceforge.net/manual/) was used to generated alignment dotplot to visualize the similarity.
### QUAST
Command:
```bash
quast.py \
-o ~/genome_analysis/analyses/02_assembly_quality_assessment/01-quast \
-r ~/genome_analysis/data/reference/OBMB01.fasta -x 700000 \
~/genome_analysis/analyses/01_genome_assembly/01-lfts-pacbio/lfts.contig1.fasta
```
- -o: output directory
- -r: reference genome
- -x: lower threshold for the relocation size
### MUMmer
Command:
```bash
mummer -b \
~/genome_analysis/data/reference/OBMB01.fasta \
~/genome_analysis/analyses/01_genome_assembly/01-lfts-pacbio/lfts.contig1.fasta \
> ~/genome_analysis/analyses/02_assembly_quality_assessment/02-mummer/output.mums
```
- -b: compute both forward and reverse complement matches
```bash
cd ~/genome_analysis/analyses/02_assembly_quality_assessment/02-mummer/

mummerplot \
-Q ~/genome_analysis/analyses/01_genome_assembly/01-lfts-pacbio/lfts.contig1.fasta \
--png \
~/genome_analysis/analyses/02_assembly_quality_assessment/02-mummer/output.mums
```
- --png: set the output terminal to png 
## Results and discussion
The [report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/yuanx749/genome_analysis/master/res/01-quast/report.html) of QUAST shows the assembly is of high quality. The GC content of my assembly is 54.22%, and the one of the paper is 54.19%. 
![QUAST](https://github.com/yuanx749/genome_analysis/blob/master/res/quast.png)
![mummer](https://github.com/yuanx749/genome_analysis/blob/master/res/out.png)
In the dotplot, the forward and reverse matches are displayed red and blue respectively. Perfect alignment will display as a red diagonal. Typically, the pattern in the graph indicates relocation. However, since prokaryotic genome is circular, and the beginning can be selected arbitrarily, these two assemblies are consistent with each other.