# Overview
Previous research has shown that short-read sequencing platforms are not able to resolve 16S resolution, particularly at the species and strain level. However, the increased availability of long-read assemblies can enable researchers to identify different copies of the repetitive elements that are found in a genome. This means that we can now determine the number of distinct alleles for something like the 16S region of a bacterial genome – something that was impossible with short-read sequencing. 

There are a couple reasons that this is an exciting development. We are now able to take 16S sequencing to a new level of clarity. Short-read sequencing can, at best, resolve to the species level – still impressive given the availability of the method. The main reason for the resolution threshold stems from the fact that shorter reads do not span the entire length of the 16S region. Without a continuous read that spans the entire coding region, we cannot differentiate pieces of 16S sequence from one allele to the other due to insufficient overlap. Regardless, the result of short-read sequencing will be the single most comprehensive version of the 16S alleles found in a genome. Because the short-read sequences have either been clustered into Operational Taxonomic Units (OTUs) or denoised as Amplicon Sequence Variants (ASVs), there will be one version that best represents all others found in the genome. This is ideal for differentiating on the genus and species level, but severely lacks the ability to look at intragenomic variation – the differences in 16S alleles within one genome.

By having access to the entire genomic sequence, we are able to see each individual copy of the 16S allele and compare them to one another. While this may seem like a relatively straightforward result of the improved resolution afforded by long-read technology, the assumption still needed to be tested. In Jeong et al. 2021, the researchers performed analyses to confirm the relationship between read-length and 16S sequence resolution. They found the long-read data to provide greater resolution when analyzing alpha-diversity, relative abundance frequency, and identification accuracy (Jeong 2021). These results give hope to our own analyses in the creation of this pipeline.


# Context
Our project looks to take advantage of the improved resolution of long-read sequencing to compare intra and inter genomic variation of the 16S region in different Eschierchia Coli strains. We want to determine the degree to which intragenomic variation differs from intergenomic variation. One reason for this would be to determine the level of specificity that can be afforded by long-read sequencing. If there is a significant difference between the two types of variation, we may be able to analyze bacterial 16S data to an even greater level of resolution than expected – to the level of different bacterial strains. Our goal is to find the distinct 16S alleles across a variety of E. Coli genomes and calculate the different kinds of variation using edit distance matrices, hierarchical clustering, and general biostatistics. We hope to determine a dissimilarity threshold by which distinct E. Coli strains can be identified by their different 16S alleles.


# Goals and Non-Goals
By the end of this semester, we will produce a python pipeline that will analyze the inter- and intra-genomic differences in the 16S region of closely related bacterial strains within the same species.

### Goals
- Have the entire pipeline run in an automated manner
- Have parameters to allow for running test data
- Make sure that code functions correctly when downloaded from repo
### Non-goals
- Pipeline works for any bacterial species. 
- Use docker to create an stable environment for future use. 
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
    1. Using only the sequences from the same accession number, you can derive the edit distance for each pair
    1. Add each edit distance for each pair to a matrix with pairwise comparisons of the sequences
    1. This matrix represents one genome. Each cell represents the edit distance between two sequences. 
1. Intervariation (between 16S rRNA genes of different genomes) (4)
    1. Merge the individual matrices representing one genome into one big 3D matrix
    1. The z axis represents the different genomes
1. Hierarchical Clustering (5)
    1. Using the R libraries factoextra and cluster and the agnes function, perform hierarchical clustering. 
    1. The clustering method is yet to be determined, but our choices are average, single, complete, centroid, and ward. The method that yields the highest agglomerative coefficient will be used for clustering. 


### Workflow Diagram
Here is a rough outline of the major steps we will need to take to create our pipeline. Each step has associated tasks that will be crossed off as they are completed. The arrows between steps indicate the logical flow of information in the pipeline. The step colors are consistent with those used in our script outline.
<img width="526" alt="Screen Shot 2023-03-31 at 1 50 31 PM" src="https://user-images.githubusercontent.com/66313537/229205233-f10fc3f4-a72b-49d1-b596-defed2a75b58.png">



### Script Outline
Here is our initial script outline. It shows the general folder structure of our repo and how the scripts will interact to carry out the pipeline. 
<img width="922" alt="Screenshot 2023-04-16 at 4 28 51 PM" src="https://user-images.githubusercontent.com/66313537/232343478-82e90227-1d87-4802-8b5a-4574b3cf6c24.png">




### Tools and Dependancies
1. Confirmed Tools and Dependencies
    1. [Python](https://www.python.org/)
    1. [BLAST](https://www.ncbi.nlm.nih.gov/books/NBK279690/)
    1. [NCBI tools](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/download-and-install/)
    1. [Biopython](https://biopython.org/)
1. Potential Tools and Dependencies
    1. [Python](https://www.python.org/)	
        1. [editdistance](https://pypi.org/project/editdistance/)
        1. [numpy](https://numpy.org/)
        1. [matplotlib](https://matplotlib.org/)
        1. [nltk.metrics.distance](https://www.nltk.org/api/nltk.metrics.html)
        1. [scipi.cluster.hierarchy](https://docs.scipy.org/doc/scipy/reference/cluster.hierarchy.html)
    1. [R](https://www.r-project.org/)
        1. [factoextra](https://cran.r-project.org/web/packages/factoextra/index.html), [cluster](https://cran.r-project.org/web/packages/cluster/index.html) R (libraries)
        1. [agnes function](https://www.rdocumentation.org/packages/cluster/versions/2.1.4/topics/agnes) (part of cluster package in R)

# Milestones
<img width="768" alt="Screenshot 2023-04-16 at 4 09 02 PM" src="https://user-images.githubusercontent.com/66313537/232342301-4bd37862-f0dd-4cd3-966b-a26232110936.png">


# References
Jeong, J., Yun, K., Mun, S. et al. The effect of taxonomic classification by full-length 16S rRNA sequencing with a synthetic long-read technology. Sci Rep 11, 1727 (2021). https://doi.org/10.1038/s41598-020-80826-9

