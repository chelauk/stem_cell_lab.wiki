
### Eli: assay gene expression following knock-down experiments
###learning:
reh=cell-line:Organism: Homo sapiens, human  /  Disease: acute lymphocytic leukemia (non-T; non-B)

RCH-ACV=established from bone marrow cells taken at relapse of common acute lymphoblastic leukemia (cALL), seven months after diagnosis, from an 8-year-old girl treated with combination chemotherapy
###Technical:
Installing BCL to fastq conversion software
Successfully installed and and ran bcl2fastq however it didn't successfully split the data into samples

this was the format I used for the samplesheet:
FCID,Lane,SampleID,SampleRef,Index,Description,Control,Recipe,Operator,SampleProject
HJVGLBGXX,,ED4_I1_Reh3_scr_1,,ATCACG,,N,,,
HJVGLBGXX,,ED4_I2_Reh3_19_1,,CGATGT,,N,,,

this failed

so I have repeated it:
[Data]		
Index	SampleID	Name
ATCACG	ED4_I1	ED4_I1_Reh3_scr_1
CGATGT	ED4_I2	ED4_I2_Reh3_19_1
TTAGGC	ED4_I3	ED4_I3_Reh3_58_1
TGACCA	ED4_I4	ED4_I4_Reh3_3-3_1
ACAGTG	ED4_I5	ED4_I5_Reh3_scr_2
GCCAAT	ED4_I6	ED4_I6_Reh3_19_2
CAGATC	ED4_I7	ED4_I7_Reh3_58_2
ACTTGA	ED4_I8	ED4_I8_Reh3_3-3_2
GATCAG	ED4_I9	ED4_I9_Reh3_scr_3
TAGCTT	ED4_I10	ED4_I10_Reh3_19_3
GGCTAC	ED4_I11	ED4_I11_Reh3_58_3
CTTGTA	ED4_I12	ED4_I12_Reh3_3-3_3
AGTCAA	ED4_I13	ED4_I13_RCH3_scr_1
AGTTCC	ED4_I14	ED4_I14_RCH3_19_1
ATGTCA	ED4_I15	ED4_I15_RCH3_58_1
CCGTCC	ED4_I16	ED4_I16_RCH3_s3-3_1
GTAGAG	ED4_I18	ED4_I18_RCH3_scr_2
GTCCGC	ED4_I19	ED4_I19_RCH3_19_2
GTGAAA	ED4_I20	ED4_I20_RCH3_58_2
GGCCAC	ED4_I21	ED4_I21_RCH3_3-3_2

the indexes are taken from:
http://support.illumina.com/content/dam/illumina-support/documents/documentation/chemistry_documentation/experiment-design/illumina-adapter-sequences_1000000002694-01.pdf

and the logic is that the pattern matches the sample names in that 17 is missing

Correct indices taken from:

https://ethanomics.files.wordpress.com/2012/03/truseq-index-sequenc.pdf

data has been generated from the bcl files.

Have decided to used kallisto for quantification.

easy install 

transcriptome index generated from here.

http://bio.math.berkeley.edu/kallisto/transcriptomes/


running kallisto to generate counts 

will follow this with analysis by sleuth to investigate differential gene expression

```
kallisto quant -i ~/references/homo_transcripts.idx $res_dir/ED4-I2-Reh3-19-1_S2_L001_R1_001.fastq.gz $res_dir/ED4-I2-Reh3-19-1_S2_L001_R2_001.fastq.gz $res_dir/ED4-I2-Reh3-19-1_S2_L002_R1_001.fastq.gz $res_dir/ED4-I2-Reh3-19-1_S2_L002_R2_001.fastq.gz $res_dir/ED4-I2-Reh3-19-1_S2_L003_R1_001.fastq.gz $res_dir/ED4-I2-Reh3-19-1_S2_L003_R2_001.fastq.gz $res_dir/ED4-I2-Reh3-19-1_S2_L004_R1_001.fastq.gz $res_dir/ED4-I2-Reh3-19-1_S2_L004_R2_001.fastq.gz -o ~/projects/stem_cell_lab/eli/results/ED4-I2-Reh3-19
```

I will use sleuth to quantify the kallisto outputs:

The first hurdle was that I needed to bootstrap the counts.  This makes counting much slower so it might be worth trying callisto on legion/computer science cluster. I also realised it could be threaded so definitely one for the cluster.
```
for i in ${number_list[@]};do echo kallisto quant --bootstrap-samples=100 --threads=4 index=/home/chela/references/homo_transcripts.idx $(ls /media/chela/1203-1C29/Enver_Transcend_230GB_storage/160407_NB501092_0045_AHJVGLBGXX/Data/Intensities/BaseCalls/ED4-I$i-*) -o /home/chela/projects/stem_cell_lab/eli/results/ED4-I$i-*/kallisto;sleep 20;done
```

Also need to put data in the RDS space.
Kallisto is installed on the CS cluster


Sleuth died while processing the kallisto data.  I will try and use an interactive R session on legion instead.

While working on a strategy to use ssh tunnelling/getting more RAM I am going to return to more conventional approaches.


STAR
htseq-count
DEseq2


edited a qsub script 4 cores with 8GB each should cover star 30GB requirement?

need to write htseq-count and dseq qsub scripts
slightly worried about index because -sjdboverhang is slightly larger (80 instead of 77) but apparently this shouldn't matter too much:
https://groups.google.com/forum/#!topic/rna-star/h9oh10UlvhI

used tximport package in R to import data from kallisto format to DESeq2 (need to read up on why it is not directly compatible) 

Have run initial analysis showing that the two cell types do separate in to principal components. Interesting that Reh3-3-1 is out on it's own.

![image](https://c2.staticflickr.com/8/7588/26765587424_ddac512b4a_h_d.jpg)

Now I will try analysis on the different treatment groups.

 Multi-factor designs
Experiments  with  more  than  one  factor  influencing  the  counts  can  be  analyzed  using  design  formula  that include  the  additional  variables.   By  adding  these  to  the  design,  one  can  control  for  additional  variation  in the counts.  For example, if the condition samples are balanced across experimental batches, by including the batch factor  to  the  design,  one  can  increase  the  sensitivity  for  finnding  differences  due  to condition.  There are multiple ways to analyze experiments when the additional variables are of interest and not just controlling factors (see Section 3.3 on interactions)

2/06/2016

met with eli

will try taking out the outliers
will analyse the different cells separately
will see if what ontology patterns come out of the differentially expressed genes


looking at REH cell line alone now.  Initial PCA:
[initial PCa](http://rpubs.com/chelauk/pca_reh)


looking at the data, there are inconsistencies.  I will re-run the data using Dapeng's data
Most RNA-seq folders have the following structure:
- raw_fastq: an additional copy (but with merged or split files as required) of the FASTQ data
- processed_fastq: after adapter removal and quality filter. Software: cutadapt 1.8.1 + PRINSEQ-lite 0.20.4
- fastqc: FastQC analysis on the processed fastq files. Software: FastQC v0.10.1
- bam: tophat2 alignments (ref: hg19 or mm9) with selection of unique mapping. Software: TopHat v2.0.11
- cufflink_results: includes the original output from the software, by input file (ref gene models: UCSC hg19 or mm9). Software: cufflinks v2.2.0
- cufflink: gene expression level results for each input file
- cufflink_isoform: transcript expression level results for each input file
- expression_matrix: combined results of expression results (gene, isoforms or both)
- DEGs: expression comparison with DESeq2. Software: featureCounts from Rsubread + DESeq2 on Legion



### RNASeq was done on 3 cell lines - Reh, NALM, RCH-ACV and 2 time points for all: D0 (48h post transduction) and D3 (5 days after transduction and 3 days after sorting)


all files taken from:
```
 Dapeng/standard_result_files/projects/Elitza_final_backup/raw_fastq/
```
The Samples as I understand them:

Day 0(48 hrs after transduction)
```
 ├── REH-scr  
 │   ├── replicate_1 ── fastq_raw   
 │   │                          ├─ Reh-scrambled_S8.R1.fastq.gz  
 │   │                          └─ Reh-scrambled_S8.R2.fastq.gz  
 │   ├── replicate_2 ── fastq_raw     
 │   │                          ├─ Rehscr_2.R1.fastq.gz    
 │   │                          └─ Rehscr_2.R2.fastq.gz          
 │   └── replicate_3 ── fastq_raw     
 │                              ├─ Rehscr_3.R1.fastq.gz    
 │                              └─ Rehscr_3.R2.fastq.gz                 
 ├── REH-3    
 │   ├── replicate_1 ── fastq_raw     
 │   │                          ├─ Reh3_3_1.R1.fastq.gz    
 │   │                          └─ Reh3_3_1.R2.fastq.gz    
 │   ├── replicate_2 ── fastq_raw     
 │   │                          ├─ Reh3_3_2.R1.fastq.gz    
 │   │                          └─ Reh3_3_2.R2.fastq.gz           
 │   └── replicate_3 ── fastq_raw     
 │                              ├─ Reh3_3_3.R1.fastq.gz    
 │                              └─ Reh3_3_3.R2.fastq.gz    
 ├── REH-58    
 │   ├── replicate_1 ── fastq_raw     
 │   │                          ├─ Reh-58_S11.R1.fastq.gz    
 │   │                          └─ Reh-58_S11.R2.fastq.gz    
 │   ├── replicate_2 ── fastq_raw     
 │   │                          ├─ Reh58_2.R1.fastq.gz    
 │   │                          └─ Reh58_2.R2.fastq.gz       
 │   └── replicate_3 ── fastq_raw     
 │                              ├─ Reh58_3.R1.fastq.gz    
 │                              └─ Reh58_3.R2.fastq.gz    
 │── REH-19    
 │   ├── replicate_1 ── fastq_raw     
 │   │                          ├─ Reh-19_S10.R1.fastq.gz    
 │   │                          └─ Reh-19_S10.R2.fastq.gz    
 │   ├── replicate_2 ── fastq_raw     
 │   │                          ├─ Reh19_2.R1.fastq.gz    
 │   │                          └─ Reh19_2.R2.fastq.gz           
 │   └── replicate_3 ── fastq_raw     
 │                              ├─ Reh19_3.R1.fastq.gz    
 │                              └─ Reh19_3.R2.fastq.gz    
 │── REH-empty    
 │   ├── replicate_1 ── fastq_raw     
 │   │                          ├─ Reh-empty_S7.R1.fastq.gz    
 │   │                          └─ Reh-empty_S7.R2.fastq.gz    
 │   ├── replicate_2 ── fastq_raw     
 │   │                          ├─ Rehe_2.R1.fastq.gz    
 │   │                          └─ Rehe_2.R2.fastq.gz           
 │   └── replicate_3 ── fastq_raw     
 │                              ├─ Rehe_3.R1.fastq.gz    
 │                              └─ Rehe_3.R2.fastq.gz    
 │── REH-12    
 │   ├── replicate_1 ── fastq_raw     
 │   │                          ├─ Reh-12_S9.R1.fastq.gz    
 │   │                          └─ Reh-12_S9.R2.fastq.gz    
 │   ├── replicate_2 ── fastq_raw     
 │   │                          ├─ Reh12_2.R1.fastq.gz    
 │   │                          └─ Reh12_2.R2.fastq.gz           
 │   └── replicate_3 ── fastq_raw     
 │                              ├─ Reh12_3.R1.fastq.gz    
 │                              └─ Reh12_3.R2.fastq.gz    
 │── NALM-scr    
 │   ├── replicate_1 ── fastq_raw     
 │   │                          ├─ Nalm_1_scr.R1.fastq.gz    
 │   │                          └─ Nalm_1_scr.R2.fastq.gz    
 │   ├── replicate_2 ── fastq_raw     
 │   │                          ├─ Nalm_2_scr.R1.fastq.gz    
 │   │                          └─ Nalm_2_scr.R2.fastq.gz         
 │   └── replicate_3 ── fastq_raw     
 │                              ├─ Nalm_3_scr.R1.fastq.gz    
 │                              └─ Nalm_3_scr.R2.fastq.gz    
 │── NALM-19
 │   ├── replicate_1 ── fastq_raw     
 │   │                          ├─ Nalm_1_19.R1.fastq.gz    
 │   │                          └─ Nalm_1_19.R2.fastq.gz    
 │   ├── replicate_2 ── fastq_raw     
 │   │                          ├─ Nalm_2_19.R1.fastq.gz    
 │   │                          └─ Nalm_2_19.R2.fastq.gz        
 │   └── replicate_3 ── fastq_raw     
 │                              ├─ Nalm_3_19.R1.fastq.gz    
 │                              └─ Nalm_3_19.R2.fastq.gz    
 │── NALM-3    
 │   ├── replicate_1 ── fastq_raw     
 │   │                          ├─ Nalm_1_3_3.R1.fastq.gz    
 │   │                          └─ Nalm_1_3_3.R2.fastq.gz    
 │   ├── replicate_2 ── fastq_raw     
 │   │                          ├─ Nalm_2_3_3.R1.fastq.gz    
 │   │                          └─ Nalm_2_3_3.R2.fastq.gz    
 │   └── replicate_3 ── fastq_raw     
 │                              ├─ Nalm_3_3_3.R1.fastq.gz    
 │                              └─ Nalm_3_3_3.R2.fastq.gz    
 └── NALM-58    
     ├── replicate_1 ── fastq_raw     
     │                          ├─ Nalm_1_58.R1.fastq.gz    
     │                          └─ Nalm_1_58.R2.fastq.gz    
     ├── replicate_2 ── fastq_raw     
     │                          ├─ Nalm_2_58.R1.fastq.gz    
     │                          └─ Nalm_2_58.R2.fastq.gz    
     └── replicate_3 ── fastq_raw     
                                ├─ Nalm_3_58.R1.fastq.gz    
                                └─ Nalm_3_58.R2.fastq.gz   
```

#### Differential gene experiment design sample 1 vs sample 2

| Sample 1      | Sample 2       |
|---------------|----------------|
| Reh-scrambled | Reh-empty      |
| Reh-19        | Reh-scrambled  |
| Reh-3         | Reh-scrambled  |
| Reh-58        | Reh-scrambled  |
| Nalm-19       | Naml-scrambled |
| Nalm-3        | Nalm-Scrambled |
| Nalm-58       | Nalm-Scrambled |



















































