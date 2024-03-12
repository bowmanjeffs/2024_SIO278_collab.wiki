# Beaufort Lagoon Ecosystem's workflow

This Random Forest Model is based on data from the 2019 Kellogg et. al paper [Strong Seasonality in Arctic Estuarine Microbial Food Webs](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2019.02628/full)

First we pulled ASVs from [BLE LTER ASVs](https://trace.ncbi.nlm.nih.gov/Traces/index.html?view=run_browser&acc=SRR8838028&display=metadata) and metadata from [Arctic lagoons YSI and Biota stable isotopes](https://arcticdata.io/catalog/view/doi%3A10.18739%2FA29C6S18V)


[ASVs](https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_ASVs.csv.gz) file called "BLE_ASVs.csv.gz"
We then had to manually edit Metadata files to match ASVs:
[Metadata](https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/FINAL_METADATA.csv) file called "FINAL_METADATA"



Then in R we imported the metadata ASVs. We had to shift the metadata sheet down one row and to the right one column so that it aligned with the ASV file. We then merged the two files together using the merge command.

To validate the merge we made histograms, ran a metaMDS to get statistical results, stessplots, and an NMDS to visualise metaMDS results

Histograms:


<img src="https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_images/Screenshot%202024-03-05%20at%2012.35.37%20PM.png"  height="348" width="348" >

<img src="https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_images/Screenshot%202024-03-05%20at%2012.35.49%20PM.png"  height="348" width="348" >

<img src="https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_images/Screenshot%202024-03-05%20at%2012.36.01%20PM.png"  height="348" width="348" >

Histograms were made for all variables with numerical data, excluding filter size which was just 2 different filter sizes




MetaMDS and NMDS:


<img src="https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_images/NMDS.png"  height="348" width="348" >

NMDS was used to visualize the dissamilarity between variables and MetaMDS gave statistical output in numerical form to describe the dissimilarity between samples

Stressplot: 

<img src="https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_images/stress.png"  height="348" width="348" >

The stress plot is used to visualize the stress values associated with different solutions from an ordination method, such as NMDS. This will access the goodness-of-fit for the ordination 


After the data was validated, we developed the training data and developed our RF Model. This included us excluding all dependent variables that weren't of interest and testing error (figure below). One issue that arose was that we had to separate our metadata into 16s and 18s to separate eukaryotes from prokaryotes and omitted the NAs.

<img src="https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_images/Screenshot%202024-03-11%20at%206.05.23%20PM.png"  height="348" width="348" >

From here we made our first RF regression attempt using the randomForest, caret, e1071, and dplyr. The model is made by converting community structure data to relative abundance and then dividng each row by the sum of rows, assigning to a vector of the ASV counts, and relating that to relative abundance. Data was partitioned into 70% training and 30% test.
18s salinity training model:

<img src="https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_images/18s%20salinity%20training.png"  height="348" width="348" >

18s salinity validation model:

<img src="https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_images/18s%20validation.png"  height="348" width="348" >

16s salinity training model:

<img src="https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_images/16s%20salinity%20training.png"  height="348" width="348" >

16s salinity validation model:

<img src="https://github.com/bowmanjeffs/2024_SIO278_collab/blob/main/BLE/BLE_images/16s%20validation.png"  height="348" width="348" >

One issue that occurred was the sample size being too large. to reduce the stack overflow error we halved our data. Next, we predicted the dependent variable in the validation set and the training set to make a vector that has the salinity values that were predicted in the random forest model.


Lastly, We hypertuned our model. We took the trained data measured and adjusted it for the most optimized number of trees in the forest and the depth of those trees. this produced a figure as well as metrics to show significance: the out of bag (OOB) score, mtry, min.node.size, and sample fraction.




