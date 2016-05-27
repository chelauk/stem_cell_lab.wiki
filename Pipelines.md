Starting to develop methods for RNA analysis
Current aims develop RNA-seq pipelines on legion and cs 
Use STAR, TOPHAT/cufflinks and Kallisto

currently installing eHive for pipeline management

requires installation of ensembl tools and perl modules

all installed: trying a test run .. getting a segmentation fault.. getting out of my depth but will do a few tests

Still struggling with STAR keep getting segmentation faults.  I am now trying single thread + 32GB memory request

Temporary give up with cs, now trying legion.  Slightly different qsub protocols will edit cs qsub script

Continue to struggle with STAR.. the indices are so big ~30G and the memory requirements are so high 30GB that I am thinking of returning to standard RNA-seq pipeline


looking at conventional RNAseq pipeline

![](http://journals.plos.org/ploscompbiol/article/figure/image?download&size=large&id=info:doi/10.1371/journal.pcbi.1004393.g005)


There are options with regard to RNA-seq analysis:

![](https://static-content.springer.com/image/art%3A10.1186%2Fs13059-016-0881-8/MediaObjects/13059_2016_881_Fig2_HTML.gif)

Identifying novel transcripts using the short reads provided by Illumina technology is one of the most challenging tasks in RNA-seq. Short reads rarely span across several splice junctions and thus make it difficult to directly infer all full-length transcripts. In addition, it is difficult to identify transcription start and end sites [21], and tools such as GRIT [22] that incorporate other data such as 5’ ends from CAGE or RAMPAGE typically have a better chance of annotating the major expressed isoforms correctly. In any case, [ref](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0881-8)