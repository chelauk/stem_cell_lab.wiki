# Calling variants from DNA amplicons
#### 96 patient AML samples, indexed using Nextera XT and run on the miSeq
#### ~500bp amplicons, tiled to overlap and cover the region surrounding miR-142 (around 18kb region )
#### We also amplified IDH1 and IDH2 regions to check for the IDH mutations since these samples should all have either IDH1 (R132) or IDH2 mutations (either R140 or R172)

###IDH2
chr15:90,631,933-90,631,935 ( IDH2 R140)
chr15:90,631,837-90,631,839 (IDH2 R172)

### IDH1
chr2:209,113,111-209,113,113 ( IDH1 R132)

##Preliminary pipeline

Data transfer
bwa mem
gatk mutect2
using cosmic.vcf  

(maybe need normal.bam but will work without for now)

editing my ICH variant caller pipeline

using GATK hg38 resource bundle


It looks like Rachel's locations are from v37.

Shouldn't be too much trouble to translate them

translated to hg38 and extended by 50

prepared reference for bwa gatk

bwa index
picard create dict
samtools index
fixing my gatk dependency bash script now

all bams generated .. mutect having technical issues I will persist

Solved Mutect2 issues required latest GenomeAnalysisTK and java 1.8.

mounted cluster drive locally to run gatk locally

generated vcfs for all the samples

parsed the vcfs for to generate simple counts annotated with RS 