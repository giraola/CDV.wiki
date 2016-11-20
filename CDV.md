# Introduction

Welcome to the CDV package wiki! More details coming soon...

# Installation

CDV can be ran in any system with an installed R version.

     library(devtools) 
     install_github('CDV')

CDV depends on other R packages:

- ape
- ggtree
- msg
- phangorn
- phylobase
- seqinr

# Usage

CDV needs just two inputs:

*  A fasta or multifasta file containing the nucleotide sequences of the full-length H genes from unknown Canine Distemper virus strains.

*  A name prefix for the output files.

###

    CDV(test.sequences='Hgenes.fasta',output.prefix='test')

# Output

CDV will produce 5 output files (files are names according to the example prefix used above):

* **test.alignment.fasta:**