# Differential expression analysis
## Method
[**DESeq2**](https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf) was used on my laptop on the count tables of reads mapped to each gene to compare gene expression between conditions mineral vs. continuous culture.

After loading the data, DESeq analysis ([script](https://github.com/yuanx749/genome_analysis/blob/master/code/deseq2.R)) was ran. Condition was set to be continuous vs mineral cultures. Fold change was calculated as continuous values divided by mineral values, hence negative log2 fold change indicate gene expression upregualation in mineral cultures. Log 2 transform is to make change in increased and decreased directions having equal distance. 15 genes with smallest adjusted p value and 15 genes with largest absolute log2 fold change are selected to plot heatmaps, showing the most differentially expressed genes in 2 conditions.
## Results and discussion
The result table containing all the genes can be seen [here](https://github.com/yuanx749/genome_analysis/blob/master/res/table3.csv).

![heatmap1](https://github.com/yuanx749/genome_analysis/blob/master/res/Rplot1.png)
![heatmap2](https://github.com/yuanx749/genome_analysis/blob/master/res/Rplot2.png)

From the heatmaps, we can pick some genes and refer to annotation files to discuss their biological interpretations. Some are hypothetical proteins, others indicate clear adaptions to the mineral environment.
- LFTS_00351, LFT2_00353, LFTS_01814, LFTS_01815, LFTS_01816 are related to cation efflux system
- LFTS_00655, LFTS_00656, LFTS_01081, LFTS_01087, LFTS_01089 are related to flagella

They are upregulated in mineral culture with large magnitude compared to continuous culture. It is reasonable since growth on mineral comes with a high exposure of cells to heavy metals such as copper. The bacterial need efflux pump to mitigate the detrimental effect of heavy metals.

Rapid attachment to the mineral surface is critical in biomining. Bacterial use flagella to move and sense chemicals outside the cell. Hence the upregulation of genes involving the synthesis and function of flagella is helpful for biofilm formation on the ore surface.