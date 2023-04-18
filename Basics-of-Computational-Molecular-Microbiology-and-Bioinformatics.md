This page will discuss three topics:

1. Sequence alignment
2. Sequence searching
3. Sequence classification

And from the group top questions page:

“MolMicro: what the heck do they really do?”

## Sequence alignments 

### Needleman-Wunsch and Smith-Waterman (SW) algos

Published in 1970 and updated in 1981 by SW

https://www.sciencedirect.com/science/article/pii/0022283670900574

https://dornsife.usc.edu/assets/sites/516/docs/papers/msw_papers/msw-042.pdf

#### The great

Offers a guaranteed optimal alignment based on chosen scoring values: 

1. gap/insertion penalty (or reward) plus extension penalty
1. mismatches penalty (or reward)
1. matches
1. Substitution matrix can be provided with more detailed scoring depending on mutation rate probabilities

#### The not great

Big O(n<sup>2</sup>)

![Screenshot from 2023-04-17 09-29-42](https://user-images.githubusercontent.com/1760683/232554453-af061e9f-ce22-4247-b2ca-df4ff9b11b38.png)

![Screenshot from 2023-04-17 09-30-32](https://user-images.githubusercontent.com/1760683/232556137-ca26ecc1-2319-493d-b1a1-aee8abbe62d3.png)

![Screenshot from 2023-04-17 15-58-49](https://user-images.githubusercontent.com/1760683/232628163-2b570d4d-490d-4be7-9d1a-7359c8df1928.png)

Example algo opimization:

https://reader.elsevier.com/reader/sd/pii/S0019995885800462

### ssearch36

Favorite SW command line tool part of the fasta36 package

![Screenshot from 2023-04-17 10-05-00](https://user-images.githubusercontent.com/1760683/232558580-b7f262cb-4af9-44e6-b7a0-d56ebcc55362.png)

https://github.com/wrpearson/fasta36

### There is another method

![cute-cartoon-eyes-looking-down-15469 (1)](https://user-images.githubusercontent.com/1760683/232616366-f3a75849-8317-4ad9-8631-369bc3bffbad.png)

## Sequence searching

**Heuristics**

"In [mathematical optimization](https://en.wikipedia.org/wiki/Mathematical_optimization) and [computer science](https://en.wikipedia.org/wiki/Computer_science), heuristic (from Greek εὑρίσκω "I find, discover") is a technique designed for [solving a problem](https://en.wikipedia.org/wiki/Problem_solving) more quickly when classic methods are too slow for finding an approximate solution, or when classic methods fail to find any exact solution. This is achieved by trading optimality, completeness, [accuracy, or precision](https://en.wikipedia.org/wiki/Accuracy_and_precision) for speed. In a way, it can be considered a shortcut."

https://en.wikipedia.org/wiki/Heuristic_(computer_science)

### k-mer dictionary method: O(1)

Query and target sequences are divided into substrings of length k.  Target substrings are put into memory in the form of a dictionary data structure.  Query substrings are then searched against that dictionary.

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
* Groups database sequences by taxa and places group representative kmers into memory

"Kraken, uses a memory-intensive algorithm that associates short genomic substrings (k-mers) with the lowest common ancestor (LCA) taxa."

- https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6883579/

## Multiple alignments (MSA)

1. Relies on lots of pairwise alignments with some optimizations.
2. The latest multiple sequence algos use a heuristic of creating an accurate multiple alignment from a small number of highly similar sequences (usually from the same gene) to then generate either a consensus sequence or alignment model.  That consensus/model is then used to reduce the complexity of creating or adding new sequences to the MSA.

### Hidden Markov Model

Fav MSA tool: HMMER (HMALIGN and HMSEARCH) and Infernal (CMALIGN and CMSEARCH) - http://eddylab.org/

Initial multiple alignment is extremely costly but adding subsequent sequences has O(n) complexity.

Hidden Markov chain is used to predict weather forecasts and stock market values.

Multiple alignments are the backbone of phylogenetics which is really the backbone for how we curate reference sequences.  In general, phylogenetics offer a way to group and sort sequences, create phylogenetic trees and doing phylogenetic sequence classifications.

## Sequence classification

Sequence classification is the core of what we do in our group.

Turn specimens into biological taxonomy classifications

![Screenshot from 2023-04-17 10-46-17](https://user-images.githubusercontent.com/1760683/232567896-b1caed1e-e6a5-49f2-99a0-d342c53361fe.png)

Classifications are made using lot of different techniques

![Screenshot from 2023-04-17 12-57-24](https://user-images.githubusercontent.com/1760683/232596688-d3912a20-778a-4c43-a878-88ed8a1d9084.png)

### 16S in-house pipeline

1. Specimen - abscess, mucus, piece of flesh, a dolphin fin
1. Make DNA
1. Amplify a gene (16S gene)
1. Sequence DNA
1. Process DNA - dada2
1. BLAST DNA
1. Groups results by taxonomy and SW alignment identity (bases pair differences)
1. Generate a report
1. Directors and lab researchers validate results

## Future projects

1. Using 1,600 base pair 16S taxonomy data to optimize classifications using average base pair differences

![by_rank](https://user-images.githubusercontent.com/1760683/232597470-fe90130f-511d-4e0c-9851-d26404f3aadf.png)

