Welcome to my bioinformatics 10 best tips wiki!

### 10. Docker

* [https://www.docker.com](https://www.docker.com/)

bash shortcut:

```
cat dr
#!/usr/bin/env bash
pattern=$1
shift 1
image=$(docker images --format "{{.Repository}}:{{.Tag}}" | grep $pattern)
docker run --volume $(pwd):$(pwd) --workdir $(pwd) $image $@
```

example usage

```
docker images
REPOSITORY                       TAG                 IMAGE ID            CREATED             SIZE
ubuntu                           18.04               2c047404e52d        2 weeks ago         63.3MB
quay.io/biocontainers/infernal   1.1.3--h516909a_0   b679b44fb51b        3 months ago        42.5MB
drun infernal:1.1.3 echo hello world
hello world
```

### 9. Nextflow, aws_batch and scons_batch

* [https://www.nextflow.io](https://www.nextflow.io/)
* [https://github.com/crosenth/aws_batch](https://github.com/crosenth/aws_batch)
* [https://github.com/crosenth/scons_batch](https://github.com/crosenth/scons_batch)

```
aws_batch -v --job-queue some-queue --command "nextflow tutorial.nf" docker pull quay-io-biocontainers-nextflow-nf
SUBMITTED
RUNNABLE
STARTING
N E X T F L O W  ~  version 20.10.0
executor >  local (3)
[69/c8ea4a] process > splitLetters   [100%] 1 of 1 ✔
[84/c8b7f1] process > convertToUpper [100%] 2 of 2 ✔
HELLO
WORLD!
SUCCEEDED
```

### 8. csvkit, csvpandas

[https://github.com/wireservice/csvkit](https://github.com/wireservice/csvkit)
[https://github.com/crosenth/csvpandas](https://github.com/crosenth/csvpandas)

bash shortcut:

```
cat cl
#!/usr/bin/env bash
csvpandas look "$@" | less -S
```

example usage:

```
cl blast.csv
|------+---------+----------------------------------+------------|
| name | rank    | tax_name                         | likelihood |
|------+---------+----------------------------------+------------|
| seq1 | species | Streptococcus cristatus          | 0.9284     |
| seq2 | species | Streptococcus parasanguinis      | 0.9991     |
| seq3 | genus   | Streptococcus                    | 0.9588     |     
| seq4 | species | Streptococcus pneumoniae         | 0.9806     |     
| seq5 |         | DISTANT                          | 0.7237     |     
| seq6 |         | DISTANT                          | 1.0        |     
| seq7 | genus   | Streptococcus                    | 0.8751     |
| seq8 | species | Streptococcus cristatus          | 0.8653     |
|------+---------+----------------------------------+------------|
```

### 7. biopython

[https://biopython.org/](https://biopython.org/)

example usage:

```
cat example.py
#!/usr/bin/env python3
import sys

from Bio import SeqIO, Phylo #, ...


if __name__ == '__main__':
    for sequence in SeqIO.parse('sequence.fasta', 'fasta'):
         print(sequence)
    sys.exit()
```

### 6. mefetch

[https://github.com/crosenth/medirect](https://github.com/crosenth/medirect)

```
mefetch -id KN150849 -db nucleotide -email user@ema.il -format ft | ftract --feature rrna:product:16s
id,seq_start,seq_stop,strand
KN150849.1,594136,595654,2
KN150849.1,807985,809503,2
KN150849.1,2227751,2229271,1
```

```
mefetch -id KN150849 -db nucleotide -email user@ema.il -format ft | ftract --feature rrna:product:16s | mefetch -db nucleotide -email user@ema.il -csv -format gb -out KN150849.gb
```

### 5. seqmagick

[https://github.com/fhcrc/seqmagick](https://github.com/fhcrc/seqmagick)

bash shortcut:

```
grep seqmagick ~/.bashrc
alias sc='seqmagick convert'
alias si='seqmagick info'
```

example usage:

```
si seqs.fasta
name        alignment    min_len   max_len   avg_len  num_seqs
seqs.fasta  FALSE              5       120        12        71
sc --head 2 seqs.fasta -
>seq1
GACGAACGCTGGCG
>seq2
CGTGCCTAATACATGCA
```

### 4. vsearch / ssearch36
### 3. av
### 2. classifier
### 1. deenurp filter_outliers

special mention: dada2, taxtastic, hgrep / grep, rras