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

The genome assembly was performed by using the software Canu for the Pacbio data. No pre-processing is necessary before using this software because the quality control and trimming are done by the software itself. The output file _Efaecium.report_ it's possible to see most of the assembly analysis. In the input data (the raw data) there are 77120 reads with an overlap and 23716 reads with no overlap. Since there are a lot of reads with no overlap, it's good to keep that in mind due to it could affect the result. Because it's the overlapping reads that could be joined together and form contigs.
In the file Efaecium.contigs.layout.tigInfo we get a list of the contigs, coverage, length, number of reads and other metadata. According the paper they found one chromosome (of ~2 700 000 nt) and six plasmids which should give us seven contigs. However, according to .report file Canu found nine contigs. The size of the largest contig was 2 763 567 nt which matches the size of the chromosome. The coverage of that contig is 34.72, which is also the highest coverage score.

## Illumina

Since there is a decrease in the Phred-score the sequence needs trimming. This is done by using Trimmomatic. The settings I used, which is also possible to see in my script (trimmomatic_E745.sh), I set the parameters LEADING: 36, TRAILING: 36 and MINLEN: 36 to be able to remove the worse part of the sequence. 

# Assembly evaluation

## PacBio

For the assembly evaluation, I used Quast, which gives statistical information. The reference genome was achieved from NCBI (https://www-ncbi-nlm-nih-gov.ezproxy.its.uu.se/assembly/GCF_001720945.1). Some statistics show that the alignment was pretty good because the NG50, according to the report.txt file, was 2763567. This is good because it's an indication of long contigs in the alignment and no fragmented alignment. Also, the genome fraction was 82.269% (the percentage of the aligned bases in the reference genome).

## Illumina

I used FASTAQC again to evaluate the assembly.

<img width="803" alt="Screenshot 2022-05-19 at 15 13 09" src="https://user-images.githubusercontent.com/102215578/169301662-a69a60f1-c4e9-483c-9587-9a36abaa0376.png">

_Figure 4: Read quality control after trimmomatic for the forward sequence_

<img width="803" alt="Screenshot 2022-05-19 at 15 14 37" src="https://user-images.githubusercontent.com/102215578/169301908-f1bac10e-79d9-4c50-b82f-b616ae30fe40.png">

_Figure 5: Read quality control after trimmomatic for the reverse sequence_

As it's possible to see the reverse sequences' Phred-score has improved and therefore the assembly has been successful. 

# Annotation

For the structural and functional annotation, I used Prokka. The software could detect 3118 CDS (coding sequences), 18 rRNA, 70 tRNA and 1 tmRNA. The number of CDS that I detected in comparison to the paper was nearly the same (I detected 23 more). 

# Synteny and homology search

<img width="1199" alt="Screenshot 2022-05-17 at 13 38 19" src="https://user-images.githubusercontent.com/102215578/168802315-76ecd8dd-5dfa-4528-a324-342a8fa37bb9.png">

To visualize the homology search I used ACT. For that, I used my reference genome file, that I took from NCBI, my blastn file (as the comparison file), and the contig.fasta file, which is the output from Canu. The red lines/segments are forward matches, ie the same sequence between the reference genome and the assembly, and the blue lines/segments are reverse matches (inversion). As it's possible to see in the act files I have a lot of small segments and some bigger ones (of both the forward and reverse match). The output of the blastn file (homologysearch.tab) shows that there is a high percentage of matches. This could probably mean that I have done a bad assembly and therefore I don't get a bigger segment in the ACT and instead of smaller.

# Mapping

To map the RNA-Seq reads I used BWA. I did the analysis for two different types of the environment; BH and serum. Mapping is important to be able to identify the location of genes and the distance on a chromosome. And for this project, it's important to be able to count the distribution of the genes for BH and serum. 

# Differential Expression

## HTSeq

The read counting was performed with HtSeq.

<img width="473" alt="Screenshot 2022-05-14 at 18 55 08" src="https://user-images.githubusercontent.com/102215578/168441415-80e33257-599c-4003-b40e-8fcaa308dfb2.png">

_Figure 6: The plot of the distribution of counts for BH (green) and Serum (blue), using HTSeq_

As it's possible to observe the distribution of the counts varies mainly from 0 to 400 000. However, it varies more in the higher GeneID (up to 1 000 000), which is an indication that the genes are differently expressed. It's difficult to tell if all of the genes are expressed or not, and it's not impossible that the RNA sequencing missed a specific RNA sequence.

## DESeq

<img width="473" alt="Screenshot 2022-05-14 at 19 22 16" src="https://user-images.githubusercontent.com/102215578/168442181-6c454e5e-672b-4fa6-a197-7974a9ab3145.png">

_Figure 7: Volcano plot of DeSeq_

The volcano plot shows statistical significance (see figure 5), where the blue dots indicate a p-value lower than 0.05. These genes are statistically significant because it indicates strong evidence against the null hypothesis. I choose BH as the reference, and therefore the positive upregulated genes for the genes in the serum are the ones to the most right (above 5 on the x-axis). Therefore those genes are probably very important for the bacteria. 


 



