# RNA preprocessing
## Method
[**FastQC**](https://dnacore.missouri.edu/PDF/FastQC_Manual.pdf) was used before and after trimming to check the quality of RNA short reads. [**Trimmomatic**](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) was used to trim the reads.
### FastQC
Command:
```bash
for file in ~/genome_analysis/data/RNA_raw_data/*
do
fastqc $file -o ~/genome_analysis/analyses/04_rna_preprocessing/01-fastqc
done

for file in ~/genome_analysis/data/RNA_trimmed_reads/*
do
fastqc $file -o ~/genome_analysis/analyses/04_rna_preprocessing/03-fastqc
done
```
### Trimmomatic
Command:
```bash
java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -threads 2 \
~/genome_analysis/data/RNA_raw_data/${name}_1.fastq.gz \
~/genome_analysis/data/RNA_raw_data/${name}_2.fastq.gz \
~/genome_analysis/analyses/04_rna_preprocessing/02-trimmomatic/$name.1P.fastq.gz \
~/genome_analysis/analyses/04_rna_preprocessing/02-trimmomatic/$name.1U.fastq.gz \
~/genome_analysis/analyses/04_rna_preprocessing/02-trimmomatic/$name.2P.fastq.gz \
~/genome_analysis/analyses/04_rna_preprocessing/02-trimmomatic/$name.2U.fastq.gz \
ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 \
LEADING:20 \
TRAILING:20 \
SLIDINGWINDOW:1:3 \
MINLEN:40 \
MAXINFO:40:0.5
```
In paired end mode, two input files, and 4 output files are specified, 2 for the 'paired' output where both reads survived the processing, and 2 for corresponding 'unpaired' output where a read survived, but the partner read did not.  \
Options were set to be the same as the paper.
## Results and discussion
The main purpose of trimming is to remove adapters which will lead to mapping errors because adapter sequences do not occur in genome. Take one of the file ERR2036629 as an example. The quality before trimming is low, while quality clearly improves after trimming. 
- Input Read Pairs: 24278349 
- Both Surviving: 21793091 (89.76%) 
- Forward Only Surviving: 2433801 (10.02%) 
- Reverse Only Surviving: 10914 (0.04%) 
- Dropped: 40543 (0.17%)

before                                                                            |after
----------------------------------------------------------------------------------|----------
![FastQC](https://github.com/yuanx749/genome_analysis/blob/master/res/before.png) | ![FastQC](https://github.com/yuanx749/genome_analysis/blob/master/res/after.png)