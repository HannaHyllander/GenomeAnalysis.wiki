## **Introduction**

**What is your aim with the project? What questions do you want to answer with your research?**

The aim of the project is to assemble the genome of _Enterococcus faecium_, which is a common bacteria of the human gastrointestinal tract. It's previously known that _E. faceium_ have attained resistance to multiple antibiotics, and therefore I want to examine which genes that are essential for _E. faecium_ to know how to combat it.

## **Type of analyses**

The data will be obtained from Uppmax by softlinks from the directory _/proj/genomeanalysis2022/Genome_Analysis/_

### **PacBio workflow**

The main focus is doing the basic analysis for PacBio. In this workflow is all the basic analyses included (which are listed in the student manual)

For the Illumina RNA or DNA reads I need to do trimming and quality check before and after using the software Trimmomatic (this is done by using FastQC).

![Genomeanalysis_workflow-PacBio drawio](https://user-images.githubusercontent.com/102215578/160602568-9a5e06ba-f253-416d-b082-09d221a7b5c7.png)

Information about the different software (note that the time is from previous years):

**Canu**

> Time: ~ 4,5 h (1 core)
> 
> Input: FASTA file (DNA)
> 
> Output: FASTA file (DNA)

**FastQC**

> Time: ~5 min
>
> Input: FASTAQ file (DNA)
>
> Output: HTML file with quality control

**Prokka**

> Time: < 5 min (1 core)
> 
> Input: FASTA file, .contigs.fasta file from Canu (DNA)
> 
> Output: Annotated FASTA file

**Blastn**

> Time: < 5 min 
> 
> Input: FASTA file, .contigs.fasta file from Canu (DNA) and reference genome from NCBI
> 
> Output: BLAST file

**BWA**

> Time: ~ 30 min (1 core)
> 
> Input: Annotated FASTA file (output from Prokka) and RNA seq files
> 
> Output: BAM and BAM.BAI files

**HTSeq**

> Time: ~2-7 h (1 core)
> 
> Input: BAM files
> 
> Output: Count files

**DESeq2**

> Time: Variable
> 
> Input: HTSeq file
> 
> Output: Table of up- and downregulated genes and volcano plot


### **Illumina and Nanopore workflow**

If I have the time I will also do an analysis with the data from Illumina and Nanopore. This also requires a workflow for which software should be used. Because Illumina is short-reads, in comparison to Pac Bio (which provide long-reads), you are required to do some extra step to trim the short reads. 

![Genomeanalysis_workflow-Illumina+Nanopore](https://user-images.githubusercontent.com/102215578/160596213-a4b8806d-78a7-4e63-9265-7474f36ec274.jpg)

### **Extra analysis**

If I have the time I will do extra analysis including:
* Genome assembly with Illumina and Nanopore reads
* SNPs calling (with help of mapping)
* Identify essential genes for growth in human serum based on the Tn-seq data analysis


## **Time frame**

Important deadlines for the project are 8/4 and 13/5. The analysis should be done before 13/5. I will follow the checkpoints provided in the student manual. 


## **Organization**

For the organization of the data, I'm going to make different directories for the different steps (with README files in each directory which is describing the content of the directory. I'm also going to write down each step on the way, so I remember what I have actually done. The raw data should also be in a separate file so I don't by accident modify it or delete it. The biggest file should also be compressed, in order to be able to store all data and files.
