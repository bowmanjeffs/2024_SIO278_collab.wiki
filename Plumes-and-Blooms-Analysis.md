# **Random Forest Regression Model Analysis of 18s Plumes and Blooms data from years 2011-2014**

The goal of this project is to take a supervised machine learning approach to assess our ability to predict various environmental parameters using paired 18S eukaryote community diversity samples taken across the Santa Barbara Channel.

***

## **1. Downloading the PnB 18s and environmental data from 2011-2014**

You can find the data associated with this analysis on the **EDI Data Portal** which can be accessed through the following links:

Microbial eukaryote diversity and composition: https://dex.edirepository.org/dex/profile/459

Phytoplankton oceanographic & pigment data: https://dex.edirepository.org/dex/profile/458

***
## **2. Data Wrangling**
In order to predict environmental conditions from 18S community diversity, we merged the environmental dataset with the 18S ASV sequence dataset by sample date, location, and depth. You can find the code we used to merge datasets be accessing this script: 


***

## **3. Data Quality Control **

Next, we examined the various environmental parameters for any extreme outliers. To do this, we plotted the frequency distribution of quantitative measurements for each parameter. A few examples include temperature, phosphate, particulate organic nitrogen (PON), Phaeophorbide, monovinyl chlorophyll-a. These are just a few examples of the ~50 parameters measured during the Plumes and Blooms cruises. Each of the ~50 parameters were used to develop a model in the following section. 


![Temp Hist](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/158105494/be8f1d9b-f903-4e60-97eb-ace15e10fd16)


![Phosphate](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/158105494/de69c013-555b-4b9c-8405-aac3d39c776b)


![PON](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/158105494/90e9d020-caa1-4952-9ee6-506ce8e0e4e5)


![phide](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/158105494/0d270e2b-7240-4e13-a657-a961bb2a3fed)


![chla](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/158105494/58f1e96f-f026-42a5-928f-21cd49da2691)

The general steps included: 

1. Use histograms to visualize the data via a Forloop, remove any extreme outliers if needed. 
2. Remove empty columns or columns with very little data (ie. GYRO column) 

Finally, we assessed the structure of the 18S ASV data using an ordination plot. We used a Non-metric MultiDimensional Scaling (NMDS), distance-based ordination technique.

The general steps included: 

1. Create new object with only the numeric ASV data from environmental data table
2. Remove NA values 
3. Remove ASVs with less than 10 reads across all samples
4. Use bray curtis index to plot stressplot 
5. Use the scores function from vegan to extract the site scores and convert to a data frame
6. Plot ordination 

![Ordination](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/158105494/56c48c3b-7ee7-42de-b4d0-dcf4265d7561)



Data appeared to be in good order, leading us to the next step: 
***

## **4. Running the Model **

We use a a supervised learning algorithm called a Random Forest Regression to develop our models. The first step involved partitioning our data into a training and testing subsets. We split the data into the two groups: 70% was used to train the model, and 30% was used to test the models predictive capabilities. The goal of this model is to use the relative abundance of the various ASV sequences detected in seawater sample to accurately predict an environmental parameter of interest given the relative abundance of different eukaryotic community members based on 18S ASV data. 

***

## **5. Validating and Testing the Model **

In order to validate our models function, we tested the models predictive capabilities by re-feeding the model the 70% subset of data that was initially used to train it. We expect that the predicted measurement should be close to the real measurement. To examine the performance of the model, we plotted predicted vs actual measure and ran a linear model to acquire the adjusted R^2 value. The adjusted R^2 values for all validation tests ranged from 0.985 to 0.935, indicating that all models predicted measurements close to the actual value when given the data used to initially train the model. 

A few examples of Validation Plots are given here: 







In order to test our model, 




### Summary Table 1 of 2: Indicates the environmental variable of interest, with it's adjusted R^2 value from model validation and from the model test (predictive power). The models with the best performance are shown first. 

 Showing the environmental parameters that generated a model with the highest predictive power (greater adjusted R^2 value) first. 
![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/158105494/6958c904-099c-4d1d-ac80-07cd5c8dbf90)



Summary Table 2 of 2: Indicates the environmental variable of interest, with it's adjusted R^2 value from model validation and from the model test (predictive power).

![image](https://github.com/bowmanjeffs/2024_SIO278_collab/assets/158105494/6a69aea4-023b-4832-92bf-c6e65bbe188b)





























# Pivoting ASV data to match Environmental data labels 
1. Make sample ID that matches environmental data to relative abundance of each ASV
  
2. Pivot the P2B data table so sample ID is matched with ASV relative abundance and ASV is the column title

3. Combine reformatted data into final table

4. Convert final table into **final csv**

# Review and Quality Control of Environmental and ASV Data 

Packages: library(dplyr) library(tidyr) library(vegan) library(ggplot2)

1. read in data **(final csv)**

2. Find any extreme outliers found in the environmental parameters 

3. Use histograms to visualize the data via forloop

4. Remove only zero values

5. Download the final dataframe without NA or zero value samples 






  