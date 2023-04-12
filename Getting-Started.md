1. [Installation requirements](https://github.com/M-iguel/CM/wiki/Getting-Started#installation-requirements)
1. [Setup Environment](https://github.com/M-iguel/CM/wiki/Getting-Started#setup-environment)
1. [Downloading Sequences](https://github.com/M-iguel/CM/wiki/Getting-Started#downloading-sequences)
1. [Editing Configuration File](https://github.com/M-iguel/CM/wiki/Getting-Started#editing-configuiration-file)



## Installation Requirements ##

blastdb --> explain NR, REFSEQ_PROTEIN y REFSEQ_SELECT<br>
MAFFT v??<br>
FASTTREE v??<br>
??

## Setup Environment ##

create conda environment<br>
install ContextMirror from PyPl<br>

`pip install ContextMirror`

Alternatively

`git clone https://github.com/M-iguel/CM`

## Downloading Sequences ##
What kind of file does ContextMirror need?<br>
Multifasta file of a set of sequences.<br>
How to download a full proteome from NCBI<br> 
How to download a set of sequences from NCBI<br> 
Why refseq database?<br>
explain why we take the sequences from the refseq database (redundancy, representatives, ...)<br>

## Editing Configuration File ##

What is in the configuration file and why do we need it<br>

PATHS<br>

explain how to put the blastdb path in the configuration file<br>
explain how to put the name of the input file name<br>

PARAMETERS<br>

Number of common species<br>

#### Advanced Options<br>

**RBH**<br>

> evalue (def 10e-5)<br>
> %identity (def 60%)<br>

**Phylogenetic Reconstruction**<br>

> tree-building algorithm (def Neighbour-Joining)<br>
> number of bootstrap iterations (def 1000)<br>



