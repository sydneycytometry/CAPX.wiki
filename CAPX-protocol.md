# Introduction
***

The Cytometry Analysis Pipeline for large and compleX datasets (CAPX) is workflow for discovery analysis of high-dimensional cytometry data. Specifically the CAPX workflow is provided here as a set of scripts that bring together existing clustering and data visualisation tools into a single pipeline. This is used as an analysis pipeline at the Sydney Cytometry facility for high-dimensional flow and mass cytometry data. This same approach can be undertaken largely in FlowJo or cytofkit (see https://sydneycytometry.org.au/capx for more information).

Here, data (including datasets of tens of millions of cells) is clustered using FlowSOM (https://www.ncbi.nlm.nih.gov/pubmed/25573116), subsampled (with differential downsampling options), and visualisated using tSNE (https://lvdmaaten.github.io/publications/papers/JMLR_2014.pdf, https://www.ncbi.nlm.nih.gov/pubmed/23685480) via the rtsne package (https://cran.r-project.org/web/packages/Rtsne/index.html). Subsequently, this script will also use the code from 'tSNEplots' (https://github.com/sydneycytometry/tSNEplots) to generate coloured tSNE plot images for each marker and each sample. Other scripts can be used on the output data files to give an identity to each cluster (ClusterPlots, SumTables, HeatMap_MFI).


# Setup


### Download scripts


Main script: https://github.com/sydneycytometry/CAPX

Supplementary scripts: https://github.com/sydneycytometry/CytoTools

Addition plotting scripts: https://github.com/sydneycytometry/AutoGraph

For more information on using R and RStudio, please see https://sydneycytometry.org.au/usingr.

### Installation



    ### 1.1 - Install packages (if not already installed) from CRAN
            
            ## From CRAN (required)
                if(!require('plyr')) {install.packages('plyr')}
                if(!require('data.table')) {install.packages('data.table')}
                if(!require('rstudioapi')) {install.packages('rstudioapi')}
                if(!require('devtools')){install.packages("devtools")}
            
            ## From CRAN (required for clustering and tSNE)
                if(!require('FlowSOM')) {source("https://bioconductor.org/biocLite.R") # for running FlowSOM ### POSSIBLY INSTALL FROM GITHUB
                  biocLite('FlowSOM')} 
                if(!require('Rtsne')) {install.packages("Rtsne")} # for running tSNE

            ## From CRAN (only required for plotting -- if installation unsuccessful, set Run_tSNEplots and Run_ClusterPlots to 0)
                if (!require("ggplot2")){install.packages("ggplot2")} # for plotting tSNE graphs
                if (!require("colorRamps")){install.packages("colorRamps")} # for colour scheme management
                if (!require("ggthemes")){install.packages("ggthemes")} # for plot themes
                if (!require("scales")){install.packages("scales")} # for re-scaling if necessary

            ## From Bioconductor (required)
                if(!require('flowViz')) {source("https://bioconductor.org/biocLite.R") 
                  biocLite('flowViz')}
                if(!require('flowCore')) {source("https://bioconductor.org/biocLite.R") 
                  biocLite('flowCore')}
                if(!require('Biobase')) {source("https://bioconductor.org/biocLite.R") 
                  biocLite('Biobase')}
    
            ## From Github repositories
                #if(!require('Rphenograph')){devtools::install_github("JinmiaoChenLab/Rphenograph")} # not required