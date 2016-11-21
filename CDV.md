# Introduction

Welcome to the CDV package wiki! More details coming soon...

# Installation

CDV can be ran in any system with an installed R version.

     library(devtools) 
     install_github('CDV')

CDV depends on some functions in other R packages:

- [ape](https://academic.oup.com/bioinformatics/article-abstract/20/2/289/204981/APE-Analyses-of-Phylogenetics-and-Evolution-in-R)
- [ggtree](http://onlinelibrary.wiley.com/doi/10.1111/2041-210X.12628/full)
- [msa](https://bioconductor.org/packages/release/bioc/html/msa.html)
- [phangorn](https://academic.oup.com/bioinformatics/article-lookup/doi/10.1093/bioinformatics/btq706)
- [phylobase](https://cran.r-project.org/web/packages/phylobase/index.html)
- [seqinr](http://ftp.uni-bayreuth.de/math/statlib/R/CRAN/doc/packages/seqinr.pdf)

# Usage

CDV needs just two inputs:

*  A fasta or multifasta file containing the nucleotide sequences of the full-length H genes from unknown Canine Distemper virus strains.

*  A name prefix for the output files.

###

    CDV(test.sequences='Hgenes.fasta',output.prefix='test')

# Output

CDV will produce 5 output files (files are named according to the example prefix used above):

* **test.alignment.fasta:** is the resulting alignment in fasta format after incorporating the input sequences
* **test.markers.csv:** is a tab-delimited text file showing the presence of lineage-defining molecular markers in the input sequences
* **test.table.csv:** is a tab-delimited text file showing the assigned lineage and sub-lineage of the analysed sequences
* **test.tree.nwk:** is the resulting phylogenetic tree in newick format after incorporating the input sequences
* **test.tree.pdf:** is a PDF file containing the schematic representation of the new tree, highlighting lineages and the position of the input sequences

# Citation

The development of CDV package is part of a work aiming to re-define the criteria for classifying Canine Distemper virus strains in phylogenetic lineages. The paper will be posted soon in bioRxiv meanwhile it is peer-reviewed and  published.