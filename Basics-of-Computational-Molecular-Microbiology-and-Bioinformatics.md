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

k-mer dictionary method: O(1)

Query and target sequences are broken chunks of length k.  Target sequences are put into memory in the form of a dictionary.  Query chunks are then searched against that dictionary.

![Illustration-of-the-k-mer-counting-Long-sequence-a-sequence-read-Length-3-sequence](https://user-images.githubusercontent.com/1760683/232562975-1a2243f0-d7cb-4336-8524-4b2e6ac3272c.png)

1. Not an alignment algo but can be used for sequence classification
2. Often used in modern alignment tools to reduce the number of sequences for alignment
3. Most famous example is BLAST

### BLAST

* Most famous sequence alignment algo
* Reduces the alignment space by first doing a kmer search
* Uses the kmer matches to aid SW alignments

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC441573/

### Kraken2

* Classification algo; does not return sequence alignments
* Groups database sequences by taxa and chooses a representative kmer seed (LCA) to be put into memory

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6883579/

### Classification

Turn specimens into biological taxonomy classifications

![Screenshot from 2023-04-17 10-46-17](https://user-images.githubusercontent.com/1760683/232567896-b1caed1e-e6a5-49f2-99a0-d342c53361fe.png)

## Multiple alignments

Many different ways to do it but all rely on at least 1 pairwise alignment with every other sequence or some kind of consensus sequence or consensus model (usually Hidden Markov Model) when adding a new sequence to the multiple alignment.  Before Bioinformatics Hidden Markov Models were used in weather forecasting like in the 10 day weather forecast or on wall street to predict stock prices.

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

### 16S in-house pipeline

1. Specimen - abscess, mucus, piece of flesh, a dolphin fin
1. Make DNA
1. Amplify a gene (16S gene)
1. Sequence DNA
1. Process DNA - dada2
1. BLAST DNA
1. Groups results by taxonomy and SW alignment identity (bases pair differences)
1. Generate a report
1. Lab researchers validate results

### In-house phylogeny reference database curation


