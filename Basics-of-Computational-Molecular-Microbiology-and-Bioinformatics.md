This page will discuss three topics:

1. Sequence alignment
2. Sequence searching
3. Sequence classification

And from the group top questions page:

“MolMicro: what the heck do they really do?”

## Sequence alignments - The Smith-Waterman sequence alignment

1981 3-page "Letter to the Editor" to the Journal of Molecular Biology: https://dornsife.usc.edu/assets/sites/516/docs/papers/msw_papers/msw-042.pdf

### The great

Offers a guaranteed optimal alignment based on chosen scoring values: 

a. gap penalty (or reward)+ gap extension penalty
b. mismatches penalty (or reward)
c. matches
d. Substitution matrix can be provided with more detailed scoring depending on mutation rate probabilities

### The not great

Big O(n<sup>2</sup>)

![Screenshot from 2023-04-17 09-29-42](https://user-images.githubusercontent.com/1760683/232554453-af061e9f-ce22-4247-b2ca-df4ff9b11b38.png)

![Screenshot from 2023-04-17 09-30-32](https://user-images.githubusercontent.com/1760683/232556137-ca26ecc1-2319-493d-b1a1-aee8abbe62d3.png)

Example SW opimization:

https://reader.elsevier.com/reader/sd/pii/S0019995885800462

### Tools

Favorite SW command line tool:

![Screenshot from 2023-04-17 10-05-00](https://user-images.githubusercontent.com/1760683/232558580-b7f262cb-4af9-44e6-b7a0-d56ebcc55362.png)

https://github.com/wrpearson/fasta36

## Sequence searching

Core searching algo: k-mer dictionary method

Reference sequences are broken chunks of length k and loaded into a dictionary or database.  Query sequence is also broken up into k chunks and searched with in the dictionary/database and a hit count is returned. 

1. Can be used for classification but not an alignment algo
2. Often used to reduce the set of sequences for alignment
3. Many alignment algos contain a mix of both methods, most famous example BLAST

Big O is 1

Example is Kraken2 which we are evaluating as part of a Metagenomics pipeline.  Kraken2 returns kmer hits in a highly organized/optimized database of kmers.

All sequence aligners, regardless of how magnitudes great they claim to be in their manuscripts have a Big O of (n^2).  All receive their speed benefits by either reducing the alignment space or optimizing for very specific use cases.  Anything that naively reduces the number of sequence alignments can be referred to as a heuristic which ultimately degrades the result quality.  The most common forms of heuristics are the k-mer strategy, sorting and grouping reference sequences to limit the number of searched/aligned sequences. 

Multiple alignments – Many different ways to do it but all rely on at least 1 pairwise alignment with every other sequence or some kind of consensus sequence or consensus model (usually Hidden Markov Model) when adding a new sequence to the multiple alignment.  Before Bioinformatics Hidden Markov Models were used in weather forecasting like in the 10 day weather forecast or on wall street to predict stock prices.

Multiple alignments are the backbone of phylogenetics which is really the backbone for how we curate reference sequences.  In general, phylogenetics offer a way to group and sort sequences and ultimately phylogentic trees.  

I primarily work on dev pipeline but also I work with Noah on curating reference databases using phylogentics to increase the ultimate alignment quality while reducing the alignment space for our pipelines.

Favorite molmicro tools and software packages:

ssearch36 – Command line Smith-Waterman application
HMMER (HMALIGN and HMSEARCH) and Infernal (CMALIGN and CMSEARCH) – For creating multiple alignments.
MUSCLE – decent iterative multiple alignment tool
VSEARCH – Searching
BLAST – Aligning

Favorite Python packages – Biopython, itertools, collections, csv, pandas for large data situations

None of these packages I think we should be using, only that I use them a lot.

My next project is to increase the classification algos in our pipelines. 

 
***

***
