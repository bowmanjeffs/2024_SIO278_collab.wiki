**Model Analysis of 18s Plumes and Blooms data from years 2011-2014**

***


# Downloading the PnB 18s and environmental data from 2011-2014
The **EDI Data Portal** contains the three files we downloaded for this project which can be accessed through the following links:

SCB Marine Biodiversity Observation Network, D. Catlett, D. Siegel, P. Matson, E. Wear, C. Carlson, T. Lankiewicz, and D. Iglesias-Rodriguez. 2022. Plumes and Blooms: Microbial eukaryote diversity and composition ver 1. Environmental Data Initiative. https://doi.org/10.6073/pasta/bbe75db57c4ce7f7842e22923ae6badf.

SCB Marine Biodiversity Observation Network, D. Catlett, D. Siegel, N. Guillocheau, and L. Kui. 2023. Plumes and Blooms: phytoplankton pigment concentration ver 3. Environmental Data Initiative. https://doi.org/10.6073/pasta/c6bbdf72bee131d00ad1bd24f5f74c87.

Southern California Bight MBON, D. Catlett, D. Siegel, and N. Guillocheau. 2022. Plumes and Blooms: Curated oceanographic and phytoplankton pigment observations ver 3. Environmental Data Initiative. https://doi.org/10.6073/pasta/29d4ef7976c19d6958e618d1548dcd72

# Load in the data 
Packages: library(tidyverse) library(dplyr)

Use Files titled: PnB_18sV9_protist_sequence_counts.csv, Catlett_PnB_composite_discrete_sample_2020.csv, and PnB_18sV9_protist_taxonomy_trophicMode.csv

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

Can also visualize specific Histograms with axis labels individually using _hist_ command

# Ordination

1. Create new object with only the numeric ASV data from environmental data table

2. Remove _NA_ ASV values 

3. Remove ASVs with less than 10 reads across all samples

4. Use bray curtis index to plot stressplot 

5. Use the scores function from vegan to extract the site scores and convert to a data frame

6. Display plot ordination 





  