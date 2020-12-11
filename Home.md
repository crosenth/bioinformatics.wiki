Welcome to my bioinformatics 10 best tips wiki!

### 10. Docker

* [https://www.docker.com](https://www.docker.com/)

bash shortcut:

```
cat drun
#!/usr/bin/env bash
pattern=$1
shift 1
run=$(docker images --format "{{.Repository}}:{{.Tag}}" | grep $pattern)
docker run $run $@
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

7. biopython
6. mefetch
5. seqmagick
4. vsearch / ssearch36
3. av
2. classifier
1. deenurp filter_outliers

special mention: dada2, taxtastic, hgrep / grep, rras