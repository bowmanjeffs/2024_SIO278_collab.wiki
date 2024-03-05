# Beaufort Lagoon Ecosystem's workflow

This Random Forest Model is based on data from the 2019 Kellogg et. al paper [Strong Seasonality in Arctic Estuarine Microbial Food Webs](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2019.02628/full)

First we pulled ASVs from ___ and metadata from ____


[ASVs](https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_ASVs.csv.gz) file called "BLE_ASVs.csv.gz"
We then had to manually edit Metadata files to match ASVs:
[Metadata](https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/FINAL_METADATA.csv) file called "FINAL_METADATA"



Then in R we imported the metadata ASVs. We had to shift the metadata sheet down one row and to the right one column so that it aligned with the ASV file. We then merged the two files together using the merge command.

To validate the merge we made histograms, ran a metaMDS to get statistical results, and an NMDS to visualise metaMDS results

Histograms:

metaMDS:

NMDS:
![h](BLE/BLE_images/NMDS.png)

## housekeeping code and calling things in
#Packages you will be using (may need to download first)
>library(readr)

>library(tidyverse)

>library(ggplot2)

>library(readxl)

>library(lubridate)

>library(vegan)



#Set your working directory

>setwd(“/your path/ BLE_LTER_DATA”)
#Open your CSV table 

>BLE_ASVs.csv<- read.csv("/your path/BLE_ASVs.csv.gz")
#Transpose because the .csv is currently flipped and will not merge properly with the metadata

>BLE_ASVs_flipped &lt;- t(BLE_ASVs_csv)
>Open your metadata file
>METADATA_csv -> read_csv(“/your path/FINAL_METADATA.csv”)

## Formatting datasheets and Merging

#The current format of the asv table is off and will not allow you to merge properly with your metadata so you must

**# A **

>new_headers1 <- as.character(BLE_ASVs_flipped[1,])

**# B**

>BLE_ASVs_flipped2 <- BLE_ASVs_flipped[-1, ]

**# C**

>colnames(BLE_ASVs_flipped2) <- new_headers1

#And finally add in the new column and insert row names
>BLE_ASVs_flippedfinal <- cbind(Run = rownames(BLE_ASVs_flipped2), BLE_ASVs_flipped2)

**# Merging the data**
> commoncol2 <- “Run”

> MergedData2 <- merge(METADATA_csv, BLE_ASVs_flippedfinal, by = commoncol2)
## Validating Data

**# Checking with histograms**

#Read the column of interest in MergedData2 from cell 4-23 and made histograms of numeric data using a loop and ignoring categorical data
>DataToCheck <- c("Temp(degC)", "Salinity", "DO(%)", "DO(mg/L)", "pH", "Chl(ug/L)")
>DataToCheck2 <- colnames(MergedData2)[4:23]
>for (col in DataToCheck2){
  if (is.numeric(MergedData2[[col]])){
    hist(MergedData2[[col]], main = paste("Histogram of", col), xlab = col, col = "lightblue", border
         = "black")
  } else{
    cat("Skipping", col, "as it is not number. \n")
  }
}

**# Checking with stats**
#Making a new dataset of the columns selected

>myEnvData <- c("16s_18s", "Temp(degC)", "Salinity", "DO(%)", "DO(mg/L)", "pH", "Chl(ug/L)", "H2O-δ18O(‰)", "DOC(mg/L)", "TDN(mg/L)", "NO3(μM)", "NH4(μM)", "Bacteriax108cells/L", "POC(μg/L)", "POC-δ13C(‰)", "PN(μg/L)", "PN-δ15N(‰)", "chlorophyll_a_(μg/L)")

>EnvData <- MergedData2[,which(colnames(MergedData2) %in% c(myEnvData, "sample_title", "subject"))]

#as.matrix puts the data into a matrix and na.omits removes “NA” values
>EnvData.mat <- as.matrix(EnvData[,c(1:18)])

>EnvData.mat <- na.omit(EnvData.mat)
 
BLE <- metaMDS(EnvData.mat, distance = "bray", k = 2) #what k to use → 2 makes sense since we are producing a 2 dimensional figure 
**# Stressplot**
>stressplot(BLE)
# **NMDS plots**
#Making a subset of the points in the BLE data frame and using cbind to merge with the MergedData2 with the “NA” values omitted. Then, using ggplot, made an NMDS plot
>BLE.nmds <- as.data.frame(BLE$points) 

>BLE.nmds <- cbind(BLE.nmds, na.omit(MergedData2))

>ggplot(data = BLE.nmds) + geom_point(aes(x = MDS1, y = MDS2)) + theme_bw()

