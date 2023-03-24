# Overview
The increased availability of long-read assemblies gives researchers the ability to identify different copies of the repetitive elements that are found in a genome. This means that we can determine the number of distinct alleles for something like the 16S region of a bacterial genome.
There are a couple reasons that this is an exciting development. Firstly, the most common use of the 16S region falls to 16S sequencing. 16S sequencing uses short-read sequences that have either been clustered into Operational Taxonomic Units (OTUs) or through denoising as Amplicon Sequence Variants (ASVs). The primary use case of 16S sequencing results in identifying taxa to the resolution of genus or species (depending on the percent identity of the OTU/ASV). 

# Context
What is 16S 
- specific rRNA subunit 
- explain the conserved and variable regions
Intra vs inter: intra is within and inter is between
Looking at the differences in alleles for 16S in one genome vs across multiple genomes
Advantages of using long read sequencing in relation to strain level resolution



# Goals and Non-Goals
By the end of this semester, we will produce a python pipeline that will analyze the inter- and intra-genomic differences in the 16S region of closely related bacterial strains within the same species.

Goals
- Have the entire pipeline run in an automated manner
- Have parameters to allow for running test data
- Make sure that code functions correctly when downloaded from repo
Non-goals
- Do not need pipeline to work for multiple species

# Proposed Solution
1. Download all long read and hybrid assemblies for the genomes of specified taxa (Escherichia coli). Nanopore and PacBio are typically used for long read sequencing applications. 
    a. Download all [#] E. coli genomes from NCBI’s assembly page.
    b. Write a python script to parse out genomes that were sequenced by Nanopore or PacBio. The output of this script should yield a list of accession numbers.
    c. The corresponding genomes to the accession numbers should be downloaded via NCBI command line tools
2. BLAST the subset of E. coli genomes against a 16S rRNA database
    a. Using command line BLAST, make a database of 16S rRNA genes. Since the 16S rRNA gene is highly conserved, the database does not have to be highly populated; 3-5 sequences should be sufficient.
    b. Using blastn, blast each of the E. coli genomes against the 16S rRNA database. Within each genome, for each hit to the 16S rRNA database, find the start and stop location of the 16S gene. Note: For E. coli, there are typically 7 copies/alleles of the 16S rRNA gene. 
    c. Based on the start and stop location for each of these copies, pull out each of the sequences. Start and stop location can be found by specifying “query start” and “query end” parameters in the blastn search. To pull out the sequence, use Biopython’s Seq feature. Add each sequence to a larger fasta file, which will be populated with the 16S rRNA sequences from all genomes.
3. Intravariation (within 16S rRNA genes of the same genome)
4. Intervariation (between 16S rRNA genes of different genomes)

Make a matrix based on the edit distance. 
If you have the distance, you can do hierarchical clustering. 
You can do statistics based on edit distance. 


# Milestones
