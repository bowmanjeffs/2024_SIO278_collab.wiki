**Welcome to the 2024_SIO278_collab wiki!**

The RF model created utilized data from the following study:
### Baxter, N. T., Schmidt, A. W., Venkataraman, A., Kim, K. S., Waldron, C., & Schmidt, T. M. (2019). Dynamics of Human Gut Microbiota and Short-Chain Fatty Acids in Response to Dietary Interventions with Three Fermentable Fibers. mBio, 10(1), e02566-18. [https://doi.org/10.1128/mBio.02566-18](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6355990/)


## Read in data
Packages used to read in data:
1. readxl

There were two separate files:
1. Abundance table of 16S rRNA amplicon sequencing data 
2. Metadata

The ASV file was transposed so that sample names (or "Run") were the rows and the ASVs were the columns.
The meta data was read in and did not require transposing.  
However, there were a number of NAs that needed to be removed.
A column was created containing the samples names, which we named "Run" in the both dataframes to merge the files by the sample names ("Run") into one dataframe (see line . 


install.packages("readxl")
library(readxl)
meta<-read_excel("metadata_SRP128128.xlsx")
meta<-na.omit(meta)
abundance<-read.csv("microbiome_ASVs.csv")
abundance.df<-as.data.frame(t(abundance))

colnames(abundance.df)<-abundance.df[1,]
abundance.df<-abundance.df[-1,]

abundance.df$Run<-rownames(abundance.df)
asv.meta<-merge(meta, abundance.df, by = "Run")
library(dplyr)

rownames(asv.meta)<-asv.meta$Run
asv.meta<-asv.meta[, -1]

#======Quality control

##The variables in the metadata were classified incorrectly, where numeric data was classified as character data.  All relevant variables and ##factors were re-formatted to reflect correct classification for downstream visualization and analysis.

#microbiome/R_Scripts/2024-02-06_datavis_and_QC.R
# ---- format data ----
asv.meta.df$Butyrate <- as.numeric(asv.meta.df$Butyrate)
asv.meta.df$Acetate <- as.numeric(asv.meta.df$Acetate)
asv.meta.df$Propionate <- as.numeric(asv.meta.df$Propionate)
asv.meta.df$supplement <- as.factor(asv.meta.df$supplement)
my.asv.cols <- asv.meta.df[,c(50:ncol(asv.meta.df))]
asv.meta.df <- asv.meta.df[,-c(50:ncol(asv.meta.df))]
my.asv.cols <- mutate_all(my.asv.cols, function(x) as.numeric(as.character(x)))
asv.meta.df <- cbind(asv.meta.df, my.asv.cols)
asv.meta.df$subject <- substr(asv.meta.df$sample_title, 1, 4)

#The study contained categorical data, before and during (treatments).  The data were separated based on those categories.

asv.meta.df.before <- asv.meta.df[which(asv.meta.df$status == "before"),]
asv.meta.df.during <- asv.meta.df[which(asv.meta.df$status == "during"),]

#visualize the distribution of the data, use Histograms for each of the two dataframes and for each of the variables:

# butyrate
hist(asv.meta.df.before$Butyrate)
hist(asv.meta.df.during$Butyrate)
# acetate
hist(asv.meta.df.before$Acetate)
hist(asv.meta.df.during$Acetate)
# propionate
hist(asv.meta.df.before$Propionate)
hist(asv.meta.df.during$Propionate)
# test ASV
hist(asv.meta.df.before$ATCGGAATTACTGGGCGTAAAGGGTGCGCAGGCGGTTGAGTAAGACAGATGTGAAATCCCCGAGCTTAACTCGGGAATGGCATATGTGACTGCTCGACTAGAGTGTGTCAGAGGGAGGTGGAATTCCACGTGTAGCAGTGAAATGCGTAGATATGTGGAAGAACACCGATGGCGAAGGCAGCCTCCTGGGACATAACTGACGCTCAGGCACGA)

#For multivariate data such as microbiome data, it is helpful to visualize it in an ordination plot, such as in a non-metric multidimensional scale (NMDS).  This can help reveal any obvious grouping or clustering of samples based on variables or factors. 

# ---- ordinations ----

my.scfa.names <- c("Acetate", "Butyrate", "Propionate")
scfa.df.before <- asv.meta.df.before[,which(colnames(asv.meta.df.before) %in% c(my.scfa.names, "sample_title", "subject"))]
scfa.df.during <- asv.meta.df.during[,which(colnames(asv.meta.df.during) %in% c(my.scfa.names, "sample_title", "subject"))]
scfa.mat <- as.matrix(scfa.df.during[,c(1:3)])
scfa.mat <- na.omit(scfa.mat)
# dimcheckMDS(scfa.mat)
NMS <- metaMDS(scfa.mat, distance = "bray", k = 3)
# goodness(NMS)
stressplot(NMS)
scfa.nmds <- as.data.frame(NMS$points)  #Using the scores function from vegan to extract the site scores and convert to a data.frame
scfa.nmds <- cbind(scfa.nmds, na.omit(scfa.df.during))
ggplot(data = scfa.nmds) +
  geom_point(aes(x = MDS1, y = MDS2)) +
  theme_bw()

# ASVs
asv.df.during <- asv.meta.df.during[,c(50:ncol(asv.meta.df.during)-1)] # only numeric ASV data
# asv.df.during <- mutate_all(asv.df.during, function(x) as.numeric(as.character(x)))
asv.df.during <- na.omit(asv.df.during)
asv.df.during <- asv.df.during[which(rowSums(asv.df.during) > 4000),]
asv.df.during <- asv.df.during[,which(colSums(asv.df.during) > 10)] # remove ASVs with less than 10 reads across all samples
asv.mat <- as.matrix(asv.df.during)
# dimcheckMDS(asv.mat)
NMS <- metaMDS(asv.mat, distance = "bray", k = 3)
# goodness(NMS)
stressplot(NMS)
asv.nmds <- as.data.frame(NMS$points)  #Using the scores function from vegan to extract the site scores and convert to a data.frame
# asv.nmds <- cbind(asv.nmds, na.omit(asv.df.during))
@@ -105,6 +108,7 @@

ggplot(data = asv.nmds) +
  geom_point(aes(x = MDS1, y = MDS2)) +
  labs(x = "Dim 1", y = "Dim 2") +
  theme_bw()








