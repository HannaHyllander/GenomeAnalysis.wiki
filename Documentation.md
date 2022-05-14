# Reads Quality Control

## PacBio

See DNA assembly for PacBio.

## Illumina 

Before you can assembly your Illumina data it's essential to check the quality of the raw data, which is done by using the software FastQC. If the quality of the raw data is bad (eg bad quality score), trimming is needed. 

For the output I gained two .HTML files (one per each raw data file that was checked):
> * Forward: file:///Users/hannahyllander/Downloads/P44/E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html

> * Reverse: file:///Users/hannahyllander/Downloads/P44/E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html

<img width="799" alt="Screenshot 2022-05-14 at 11 47 30" src="https://user-images.githubusercontent.com/102215578/168420575-88f70207-0b58-4a37-b631-95548cfc74c8.png">

_Figure 1: Quality check for the forward raw data using FastQC_

<img width="799" alt="Screenshot 2022-05-14 at 11 49 03" src="https://user-images.githubusercontent.com/102215578/168420621-9a9c8459-6ccf-48b5-96e9-e5116f203b31.png">

_Figure 2: Quality check for the reverse raw data using FastQC_

<img width="799" alt="Screenshot 2022-05-14 at 11 58 40" src="https://user-images.githubusercontent.com/102215578/168420953-3e34ee58-f076-4027-b8b6-616f52d1cdf9.png">

_Figure 3: The adapter content for both of the raw data files_

As it's possible to see the reverse raw data (see Figure 2) have a bad quality score between the base pair ~ 72-90, which is needed to be trimmed in the DNA assembly. 


# DNA assembly

## PacBio

The genome assembly was performed by using the software Canu for the Pacbio data. No pre-processing is necessary before using this software because the quality control and trimming is done by the software itself. 

# Assembly evaluation


# Annotation


# Mapping


# Differential Expression

 



