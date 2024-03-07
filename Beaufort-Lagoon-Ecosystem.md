# Beaufort Lagoon Ecosystem's workflow

This Random Forest Model is based on data from the 2019 Kellogg et. al paper [Strong Seasonality in Arctic Estuarine Microbial Food Webs](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2019.02628/full)

First we pulled ASVs from ___ and metadata from ____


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

The stress plot is used to visualize the stress values associated with different solutions from an ordination method, such as NMDS. This will accesss the goodness-of-fit for the ordination 


