# Overview
The increased availability of long-read assemblies gives researchers the ability to identify different copies of the repetitive elements that are found in a genome. This means that we can determine the number of distinct alleles for something like the 16S region of a bacterial genome.

There are a couple reasons that this is an exciting development. Firstly, the most common use of the 16S region falls to 16S sequencing. 16S sequencing uses short-read sequences that have either been clustered into Operational Taxonomic Units (OTUs) or through denoising as Amplicon Sequence Variants (ASVs). The primary use case of 16S sequencing results in identifying taxa to the resolution of genus or species (depending on the percent identity of the OTU/ASV). 

# Context
Our project looks to take advantage of this newfound data to compare the dissimilarity of the difference between a 16S region and its alternate alleles within a single genome and then across genomes. This would be intra-variation and inter-variation, respectively. Our goal is to take a variety of 16S regions from different _E. coli_ strains and compare intra-variation and inter-variation using different bioinformatics methods – edit distance matrices, hierarchical clustering, and general biostatistics.



# Goals and Non-Goals
By the end of this semester, we will produce a python pipeline that will analyze the inter- and intra-genomic differences in the 16S region of closely related bacterial strains within the same species.

### Goals
- Have the entire pipeline run in an automated manner
- Have parameters to allow for running test data
- Make sure that code functions correctly when downloaded from repo
### Non-goals
- Do not need pipeline to work for multiple species
# Proposed Solution
### Workflow
1. Download all long read and hybrid assemblies for the genomes of specified taxa (Escherichia coli). Nanopore and PacBio are typically used for long read sequencing applications. 
    1. Download all [#] E. coli genomes from NCBI’s assembly page.
    2. Write a python script to parse out genomes that were sequenced by Nanopore or PacBio. The output of this script should yield a list of accession numbers.
    3. The corresponding genomes to the accession numbers should be downloaded via NCBI command line tools
2. BLAST the subset of E. coli genomes against a 16S rRNA database
    1. Using command line BLAST, make a database of 16S rRNA genes. Since the 16S rRNA gene is highly conserved, the database does not have to be highly populated; 3-5 sequences should be sufficient.
    2. Using blastn, blast each of the E. coli genomes against the 16S rRNA database. Within each genome, for each hit to the 16S rRNA database, find the start and stop location of the 16S gene. Note: For E. coli, there are typically 7 copies/alleles of the 16S rRNA gene. 
    3. Based on the start and stop location for each of these copies, pull out each of the sequences. Start and stop location can be found by specifying “query start” and “query end” parameters in the blastn search. To pull out the sequence, use Biopython’s Seq feature. Add each sequence to a larger fasta file, which will be populated with the 16S rRNA sequences from all genomes.
3. Intravariation (within 16S rRNA genes of the same genome)
    1. Parse through the multi-fasta file by accession number
    2. Using only the sequences from the same accession number, make pairwise distance matrices
    3. From each matrix, you can derive the edit distance. 
4. Intervariation (between 16S rRNA genes of different genomes)
    1. Using all of the sequences in the multi-fasta file, make pairwise distance matrices
    2. From each matrix, you can derive the edit distance
5. Hierarchical Clustering
    1. Using the R libraries factoextra and cluster and the agnes function, perform hierarchical clustering on the collection of pairwise distance matrices (first, within genomes and second, between genomes)
    1. The clustering method is yet to be determined, but our choices are average, single, complete, centroid, and ward. The method that yields the highest agglomerative coefficient will be used for clustering. 


### Workflow Diagram
![Screen Shot 2023-03-23 at 10 33 36 PM](https://user-images.githubusercontent.com/66313537/227417635-9492b9f5-3c55-40e2-a8b2-dd2a2a01eb2b.png)

### Script Outline
![IMG_2629](https://user-images.githubusercontent.com/66313537/227419304-5e6dee45-6bd6-4c7c-9e93-11e11f022377.png)

### Tools and Dependancies


# Milestones
![Screen Shot 2023-03-23 at 11 06 07 PM](https://user-images.githubusercontent.com/66313537/227421819-ebcbb29a-8262-48a7-a468-ccb5ffd09395.png)
