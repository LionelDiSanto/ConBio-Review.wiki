# Welcome to the ****_Di Santo and Hamilton 2020 under review_**** wiki!

On this page, you will find a description of all files available in the _Code_ section.

## Variation Partitioning
This folder contains all datasets and files required to replicate our variation partitioning analyses.

1. ****RDATA**** is the folder containing genetic or genomic datasets either in a comma-delimited format (_.csv_) or population genetic format readable in R (_.fstat_, _.gtx_). This path also contains environmental files (values of all 79 climatic variables as well as elevation) used to estimate population environmental differentiation for all species (files containing __envir_ in their name).

2. ****R Scripts**** is the folder containing R scripts used to (i) calculate pairwise genetic distance between populations of all species (_Quantification_of_distance_matrices.R_), (ii) perform variation partitioning (_Variation_partitioning.R_), and (iii) bootstrap variance partitions for each genetic marker class (_Variation_paritioning_stats.R_). _Quantification_of_distance_matrices.RData_ is a loadable object in R that contains genetic pairwise distances for all 19 genetic and genomic datasets, while _Varpart_dataset.csv_ is a comma-delimited file containing variance partitions for all three genetic marker classes (neutral, functional and adaptive) used for bootstrapping.

## Idealized and Realistic Simulations