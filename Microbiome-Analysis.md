Data utilized were from:
### Baxter, N. T., Schmidt, A. W., Venkataraman, A., Kim, K. S., Waldron, C., & Schmidt, T. M. (2019). Dynamics of Human Gut Microbiota and Short-Chain Fatty Acids in Response to Dietary Interventions with Three Fermentable Fibers. mBio, 10(1), e02566-18. [https://doi.org/10.1128/mBio.02566-18](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6355990/)

## Download the data
1. To download the data, you will need to download the SRA tool kit.  [SRA Toolkit Guide](https://www.ncbi.nlm.nih.gov/books/NBK242621/). 
2. Download the data from NCBI. There should be two files: 
    1. Abundance table of 16S rRNA amplicon sequencing data
    2. Metadata

## Read in data
Packages used to read in data: readxl, tidyverse


## Merge ASV abundance table with metadata  
(Refer to "2024-01-30_merge_abundance_and_metadata.R")
1. The ASV file was transposed so that sample names (or "Run") were the rows and the ASVs were the columns.
2. The meta data did not require transposing.  
3. A column was created containing the samples names in the ASV file, in both dataframes to merge the files by the sample names into one dataframe (line 31).


## Data quality control 
(Refer to "2024-02-06_datavis_and_QC.R")

Packages used: dplyr, ggplot2, tidyverse, lubridate, plotly, patchwork, goeveg

1. Remove NAs and NANs.
2. The variables in the metadata were classified incorrectly, where numeric data was classified as character data.  All relevant variables and factors were re-formatted to reflect correct classification for downstream visualization and modeling. 
3. Remove samples (rows) with low reads by setting a threshold that doesn't remove too many samples from the data set. We set our threshold to 4000 reads.
4. Separate data into two datasets for "before" and "during" treatment
5. Remove ASVs (columns) with low counts, the threshold is customarily set to 10.
6. Histograms: Visualize data distribution for both of the datasets with each of the response variables:  butyrate, acetate and propionate.
7. Visualize Data with ordination plots. 
8. Extract the MDS scores to create a dataframe (line 105).
9. Plot the MDS dataframe with ggplot2.

### Data distribution of each response variable

<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/c8426557-490e-4eb8-a029-c3520946ef90">
<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/edeb99b6-d87a-484a-bbf5-ab4fb9bd3574">
<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/398d483e-4e18-47c2-8714-bcc7833e6ec6">
<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/a88171f3-428e-46e2-b364-2c9775e9b236">
<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/b24fdf48-7ab4-4077-a9e5-1a8cefbcb34c">
<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/97360849-93f5-434e-90f9-8b230d7396c4">

### Ordination Plots
<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/5827e8ff-870c-4411-936b-081dc36afc23">
<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/27125ad7-87f0-430c-9ac0-f11edbcd74ee">

Stressplot of short chain fatty acid (SCFA) dis(similarity) matrix (left), MDS ordination of SCFA data (right). 

<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/8d9b1d35-fb2c-438c-8b87-9c524874b78b">
<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/ef630d03-5763-4c2a-a9d4-91bc9cf0f484">

Stressplot of ASVs dis(similarity) matrix (left), MDS ordination of ASV data (left)

## Random Forest Modeling

Additional packages used:  Boruta, ranger   
(Refer to the code in "2024-02-13_microbiome_RF.R")

1. Split the data into training:validation, 70:30 (line 50).
2. Set up data for modeling: We used Boruta to determine which ASV predictors produce worse output than a randomized version of themselves and use/keep only the ASVs that Boruta has determined to be decent predictors (line 58).
3. Train null model (line 79). 
<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/da263109-94f5-493b-b59d-8e3da99843fd">

RF model trained on training data (70% of the data): actual observations vs model predictions

4. Calculate the root mean squared error (RMSE)of the model (line 82). This tells you the accuracy of the model when used on data that it hasn't been trained on.  
5. Predict validation data (line 90): Assessing the model on validation data
<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/28df354d-918a-4768-851c-651ba5f371db">
<img width="381" alt="image" src="https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/9772f4ae-4eb3-4c69-96f0-c146cf7b2f45">

Assessing the RF model by running on validation data: Model trained on training data, actual observations vs model predictions (left), Trained model used to predict the validation data (right)

6. Hypertune the model to establish optimal performance metrics: Define the parameter space.  There are several parameters to consider (see below, "Potential Parameters to consider"). Using 'expand.grid' make a data frame with all of the settings and ranges to try (line 113). 
Hypertune (this doesn't change the model that much, but it's standard practice)
    1. Write a for loop to capture R^2 and RMSE values for every combination of the parameter settings tested (line 121).
    2. Create a data frame of the parameter combinations and then find the best model.
    3. Iterate, use validation data to assess model performance, save metrics (the loop will add the values to the data frame each time you run the model.
7.  Create a second model based on the optimal parameter settings (line 167). 
8.  Re-train the optimized model.
9.  Re-run the model on the validation data.


### Potential Parameters to consider:
1. Number of trees 'ntree' in R package randomForest --> feel it out with 100, 200...upto 500. 
2. Number of edges 'n.edges' --> samething as 'n.tree', but different term in R package random
3. mtry --> how many times to try each
4. Node size
5. sampsize
6. OOB RMSE


## Model results 

### Butyrate
![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/04fa5d87-dde2-41ef-988c-9e82e60d841c)

Butyrate model 1:  Original null model (with unoptimized parameters) applied to validation data, RMSE = 9.40

![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/6c17b9e0-0735-48f8-811e-2fbc3673bfd3)

Butyrate model 2:  Hypertuned model (optimized parameters) trained on training data 

![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/3f8fd9b4-0cc5-4e2c-83ed-762806f954a4)

Butyrate model 3:  Hypertuned model, trained and applied to the whole during dataset, RMSE = 4.78

### Acetate
![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/c689c324-3dc7-4fc7-8f0b-07b9a286c108)

model 1:  Original null model on the validation data

![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/77c90599-5f93-496f-87eb-005123820a71)

model 2:  Hypertuned model trained on training data

![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/17aa394c-ad99-421e-a1fd-9f794e6fb419)

model 3:  Hypertuned, trained and applied to the whole during dataset

### Propionate

![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/526f0944-20ae-4438-aef2-ccdfe06d24dc)

model 1:  Original null model on the validation data

![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/c76e8c83-8201-4b86-bb39-992b55299256)

model 2: Hypertuned model retrained on training data

![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/89261b6f-1dff-4b04-80cc-b6517deedc04)

model 3: Hypertuned, trained and applied to the whole during dataset

## Butyrate Difference (during - before)
1. Create a new columns in the asv.meta.df containing the difference in SCFA (butyrate, acetate and propionate) concentrations from the 'before' and 'during' treatment datasets (lines 30 - 61). 
2. Split the data into training:validation, 70:30
3. Follow steps 2 - 9 under "Random Forest Modeling" section above.


![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/627fa9f3-8d9a-4c7d-aa62-216bb9ccbbd0)

Butyrate difference model 1:  Difference of during - before, RMSE 7.54

![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/101215846/c4afec3f-2c47-4945-a1b5-5f147da6755e)

Butyrate difference model 3 (hypertuned trained model, run on the entire dataset), RMSE 4.82






