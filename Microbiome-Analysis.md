**Welcome to the 2024_SIO278_collab wiki!**

The RF model created utilized data from the following study:
### Baxter, N. T., Schmidt, A. W., Venkataraman, A., Kim, K. S., Waldron, C., & Schmidt, T. M. (2019). Dynamics of Human Gut Microbiota and Short-Chain Fatty Acids in Response to Dietary Interventions with Three Fermentable Fibers. mBio, 10(1), e02566-18. [https://doi.org/10.1128/mBio.02566-18](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6355990/)

## Download the data
1. To download the data, you will need the SRA tool kit 
2. Download the data from NCBI. Two separate files were downloaded from NCBI (See code line 1): 
    1. Abundance table of 16S rRNA amplicon sequencing data
    2. Metadata

## Read in data
Packages used to read in data:
1. readxl


## Merge ASV abundance table with metadata

1. The ASV file was transposed so that sample names (or "Run") were the rows and the ASVs were the columns.
2. The meta data did not require transposing.  
3. A column was created containing the samples names, which we named "Run" in the both dataframes to merge the files by the sample names ("Run") into one dataframe (see line  


## Data Quality control

Packages used:
1. dplyr
2. ggplot2
3. tidyverse
4. lubridate
5. plotly
6. patchwork


1. Remove NAs and NANs.
2. The variables in the metadata were classified incorrectly, where numeric data was classified as character data.  All relevant variables and factors were re-formatted to reflect correct classification for downstream visualization and modeling. 
3. Remove samples with low reads.  We set our threshold to 4000 reads with 'rowSums'.
4. Remove ASVs with low totals. We set our threshold to 10, with 'colSums'.
5. Separate data into two datasets for "before" and "during" treatment
6. Histograms: Visualize data distribution for both of the datasets with each of the response variables:  butyrate, acetate and propionate.
7. Visualize Data with ordination plots.  You can check the stress of the MDS with 'stressplot' 
8. Extract the MDS scores to create a dataframe with 'mds$points' and 'cbind' with the relevant variables
8. Plot the MDS results with ggplot2

### Histograms
![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/499a21b4-af7b-4311-a878-b7d20a0420a3)
![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/2b24f81c-db4f-44e5-b542-b924ba6f9bdb)
![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/1e5e2cec-234a-41c2-9d4c-4db5dc500905)
![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/bc3b3b5e-e785-425c-b1db-a98b66a776f3)
![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/a4b50a2d-350c-4a1d-96bf-9dbfec9fce75)
![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/67846c1c-ffe6-4c16-802c-ce339c73c620)

### Ordination Plots


## Random Forest Modeling

1. Split the data into training:validation, 70:30.
2. Train null model
3. Predict validation data
4. Establish performance metrics
5. Hypertune (this doesn't change the model that much, but it's standard practice)
    1. Write a for loop to capture R^2 and mean squared error values for the model.
    2. Create a data frame of the parameter combinations and then find the best model.
    3. Iterate, use validation data to assess model performance, save metrics (the loop will add the values to the data frame each time you run the model.

### Potential Parameters to consider:
      1. Number of trees --> feel it out with 100, 200...upto 500.
      2. Number of edges
      3. mtry --> how many times to try each
      4. Node size
      5. sampsize
      6. OOB RMSE






