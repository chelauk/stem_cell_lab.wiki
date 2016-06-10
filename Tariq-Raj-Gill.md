 "Weissman" cells are highly purified human haematopoietic stem cells from cord blood. 
These cells were harvested fresh (and RNA made), 
or incubated for 8 hours in standard cytokines (STIF) to keep them alive, 
or for 8 hours in STIF + NOV. 
We know that treatment with Nov improves the ability of the cells to engraft in mice (ie increases their stem cell properties), and therefore  might make it easier to transplant patients with cord blood stem cells. We have some preliminary  -
 Nov treatment may cause faster transcription
faster transcription might result in less controlled splicing of mRNA, so you get a wider representation of all possible mRNA products. 
 The Nov-treated cells perform better than either fresh Weissman or STIF-treated cells in transplant,
Ideally distinguish NOV sample from the other two.
 However, the fresh cells seem to be a bit variable (probably because they have just been recovered from frozen storage and then fACS-purified - all a bit abusive!) so we/Tariq would be happy with seeing  changes in exon usage between STIF and STIF+NOV. 


Initial strategy

Kallisto to count transcripts

look at fold changes between the two cell types.

admittedly rough and ready

Next task

look at changes in patterns of transcript expression between the cell types

I am going to use a galaxy pipeline to guide me

[galaxy workflow](http://www.myexperiment.org/workflows/4126/versions/1/previews/full)

## Sequence alignment initiated using Tophat of Bernadette's Data