# Introduction

The Cytometry Analysis Pipeline for large and compleX datasets (CAPX) is workflow for discovery analysis of high-dimensional cytometry data. Specifically the CAPX workflow is provided here as a set of scripts that bring together existing clustering and data visualisation tools into a single pipeline. This is used as an analysis pipeline at the Sydney Cytometry facility for high-dimensional flow and mass cytometry data. This same approach can be undertaken largely in FlowJo or cytofkit (see https://sydneycytometry.org.au/capx for more information).

### Overview

Here, data (including datasets of tens of millions of cells) is clustered using FlowSOM (https://www.ncbi.nlm.nih.gov/pubmed/25573116), subsampled (with differential downsampling options), and visualisated using tSNE (https://lvdmaaten.github.io/publications/papers/JMLR_2014.pdf, https://www.ncbi.nlm.nih.gov/pubmed/23685480) via the rtsne package (https://cran.r-project.org/web/packages/Rtsne/index.html). Subsequently, this script will also use the code from 'tSNEplots' (https://github.com/sydneycytometry/tSNEplots) to generate coloured tSNE plot images for each marker and each sample. Other scripts can be used on the output data files to give an identity to each cluster (ClusterPlots, SumTables, HeatMap_MFI).


# Setup

### Running the code in R studio

The CAPX and CytoTools scripts are designed to be run in a modular fashion in R studio -- i.e. a segment is executed, the output is reviewed, and then the next segment is run. For more information on using R and RStudio, please see https://sydneycytometry.org.au/usingr.

### Download scripts

Main script: https://github.com/sydneycytometry/CAPX
Supplementary scripts: https://github.com/sydneycytometry/CytoTools
Addition plotting scripts: https://github.com/sydneycytometry/AutoGraph

# Running the CAPX script

### 1. Installation and loading packages

In section 1, we will install the relevant packages (1.1), load those packages (1.2), and then set the working directory (1.3). 

Run the following (preferably one line at a time) to install the relevant packages.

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


After the packages have been installed, run each of the following lines to load the relevant packages.


    ### 1.4 Load packages       
                library('plyr')
                library('data.table')
                library('rstudioapi')
                library('devtools')
                library('FlowSOM') ###
                library('Rtsne')
                library('ggplot2')
                library('colorRamps')
                library('ggthemes')
                library('scales')
                library('flowCore') ###
                library('Biobase')
                library('flowViz') ### matrixStats

Once the packages are loaded, you can automatically set the working directory (i.e. where R will look for files) to wherever your CAPX R script is located.


    ### 1.5 - Set working directory and assign as 'PrimaryDirectory'
    
            ## In order for this to work, a) rstudioapi must be installed and b) the location of this .r script must be in your desired working directory
                dirname(rstudioapi::getActiveDocumentContext()$path)            # Finds the directory where this script is located
                setwd(dirname(rstudioapi::getActiveDocumentContext()$path))     # Sets the working directory to where the script is located
                getwd()
                PrimaryDirectory <- getwd()
                PrimaryDirectory
            

If, for some reason, the above script does not work, you can run the following to _manually_ set the working directory.
                
            ## Use this to manually set the working directory
                setwd("/Users/Tom/Desktop/Experiment")                          # Set your working directory here (e.g. "/Users/Tom/Desktop/") -- press tab when selected after the '/' to see options
                getwd()                                                         # Check your working directory has changed correctly
                PrimaryDirectory <- getwd()                                     # Assign the working directory as 'PrimaryDirectory'
                PrimaryDirectory
            


### 2. User input - data input and cleanup




    ### 2.1 - Read data into workspace
            
            ## Use to list the .fcs or .csv files in the working directory -- important, the only FCS/CSV file in the directory should be the one desired for analysis. If more than one are found, only the first file will be used
                list.files(path=PrimaryDirectory, pattern = ".fcs")     # see a list of FCS files
                list.files(path=PrimaryDirectory, pattern = ".csv")     # see a list of CSV files




### 3. User input - data management and preferences


### 4. User input - clustering and dimensionality reduction preferences


### END USER INPUT


# Data exploration and review


# Annotating clusters using TBC (TBC)


# Generating summary data using SumTables (TBC)


# Traditional plotting using AutoGraph


# Plotting MFI data using HeatMaps


# Plotting cells/cluster/sample data using HeatMaps



