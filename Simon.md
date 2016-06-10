##AH_AML rna seq samples
### qc
### align
### gene expression


#### 3 different MMP-level sorts
#### 3 different patients

 (= 9 samples, AH_1->AH_9; that is 'equivalent' to 3 conditions {MMP level}, each in triplicate {patient}, if I have this correct?).

In case of any use as a "control", I included RNA-seq library preps 1 of the MOLM-Low MMP level samples (= AH_10) and 1 of the MOLM-High MMP level samples (AH_11); these may well not be used in any gene expression comparisons for now?

Please note that 2 samples (AH_1 and AH_7) of the 11 libraries that have been sequenced have approximately 1/3 read frequency of the other 9 samples!?; I'll aim to include these 2 samples in another pooled library run (of Eli's, or someone else?), in case the absolute read number for these 2 samples needs to be increased for Chela's gene expression analysis? Chela – please keep me posted?

### for quick analysis I will use kallisto

| Sample     | NextSeq JB8 SampleID | My flag of low read % | Simon's samples (SR) |
|------------|----------------------|-----------------------|----------------------|
| 146        | JB8_N701_S505        |                       | SR                   |
| 147        | JB8_N702_S505        |                       | SR                   |
| 148        | JB8_N703_S505        |                       | SR                   |
| 148        |                      |                       |                      |
| 148        |                      |                       |                      |
| 149        | JB8_N704_S505        |                       | SR                   |
| 149        |                      |                       |                      |
| 150        | JB8_N705_S505        |                       | SR                   |
| 151        | JB8_N706_S505        |                       | SR                   |
| 152        | JB8_N707_S505        |                       | SR                   |
| 152        |                      |                       |                      |
| 154        | JB8_N708_S505        |                       | SR                   |
| 154        |                      |                       |                      |
| 154        |                      |                       |                      |
| 155        | JB8_N709_S505        |                       | SR                   |
| 155        |                      |                       |                      |
| 155        |                      |                       |                      |
| 156        | JB8_N710_S505        |                       | SR                   |
| 157        | JB8_N711_S505        |                       | SR                   |
| 157        |                      |                       |                      |
| 159        | JB8_N712_S505        |                       | SR                   |
| 160        | JB8_N701_S506        |                       | SR                   |
| 161        | JB8_N702_S506        |                       | SR                   |
| 162        | JB8_N703_S506        |                       | SR                   |
| 164        | JB8_N704_S506        |                       | SR                   |
| 165        | JB8_N705_S506        |                       | SR                   |
| 166        | JB8_N706_S506        |                       | SR                   |
| 167        | JB8_N707_S506        |                       | SR                   |
| 169        | JB8_N708_S506        |                       | SR                   |
| 170        | JB8_N709_S506        |                       | SR                   |
| AH_1       | JB8_N710_S506        | LOW                   |                      |
| AH_1       |                      |                       |                      |
| AH_2       | JB8_N711_S506        |                       |                      |
| AH_2       |                      |                       |                      |
| AH_2       |                      |                       |                      |
| AH_3       | JB8_N712_S506        |                       |                      |
| AH_3       |                      |                       |                      |
| AH_4       | JB8_N701_S507        |                       |                      |
| AH_4       |                      |                       |                      |
| AH_5       | JB8_N702_S507        |                       |                      |
| AH_5       |                      |                       |                      |
| AH_5       |                      |                       |                      |
| AH_5       |                      |                       |                      |
| AH_6       | JB8_N703_S507        |                       |                      |
| AH_6       |                      |                       |                      |
| AH_7       | JB8_N704_S507        | LOW                   |                      |
| AH_8       | JB8_N705_S507        |                       |                      |
| AH_8       |                      |                       |                      |
| AH_8       |                      |                       |                      |
| AH_9       | JB8_N706_S507        |                       |                      |
| AH_9       |                      |                       |                      |
| AH_10      | JB8_N707_S507        |                       |                      |
| AH_11      | JB8_N708_S507        |                       |                      |
| AH_11      |                      |                       |                      |
| 155_repeat | JB8_N709_S507        |                       | SR                   |
| 151_repeat | JB8_N710_S507        |                       | SR                   |
| IG_27      | JB8_N703_S503        |                       |                      |


## sequence alignment initiated using Simon's data ... Tophat