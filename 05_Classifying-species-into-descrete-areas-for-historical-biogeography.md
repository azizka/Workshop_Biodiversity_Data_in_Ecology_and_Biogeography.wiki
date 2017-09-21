## Background
The vast majority of species occurrence information available, via 'big data' aggregators as GBIF are georeferenced point locations consisting of geographic coordinates. However, most methods for ancestral area estimation require species occurrences in a limited number of discrete geographic units. A manual classification of species based on expert knowledge or graphical-user-interface based GIS software are limited in the amount of data that can be processed and often hard to reproduce. SpeciesgeocodeR implements an easy-to-use function to classify species occurrence to discrete areas, accounting for issues in data quality. You can find detailed tutorials on the software [here](https://github.com/azizka/speciesgeocodeR/wiki) and articles describing the method [here](https://academic.oup.com/sysbio/article/66/2/145/2670075/SpeciesGeoCoder-Fast-Categorization-of-Species) and [here](http://www.biorxiv.org/content/early/2015/11/24/032755).


## Outcomes
After this exercise you will be able to assign species occurrences to predefined areas in an automated way, taking into account caveats on data quality.

## Exercise
For this exercise we will use the Bombacoideae dataset ("bombacoideae_occurrences_gbif_clean.csv") as example, but you are welcome to use own data instead.

1. Classify each species of Bombacoideae ("bombacoideae_occurrences_gbif_clean.csv") as occurring or not occurring in the 14 WWF biomes. (`read_csv`, `WwfLoad`, `SpGeoCod`)
2. Look at the summary and visualization of the classification. Which species and which occurrence records could not be classified? (`summary`, `plot`)
3. Write the statistical and graphical summary to the working directory and check out the results. Which species and which occurrence records could not be classified? (`WriteOut`)
4. Write the area classification the working directory, in a format suitable for downstream analyses with (a) BioGeoBEARS, (b) BayArea and (c) in nexus format. (`WriteOut`)
5. Control the occurrence threshold option of the SpGeoOut function. Which effect do you observe, which fraction seems plausible? (`SpGeoCod`)
6. Now classify species into the bioregions obtained from Infomap bioregions in the last exercise.

## Library setup
You will need the following R libraries for this exercise, just copy the code chunk into you R console to load them. You might need to install some of them separately.

```{r}
require(speciesgeocodeR)
require(tidyverse)
require(rgdal)
```

#Solutions

## 1. Classify each species of Bombacoideae as occurring or not occurring in the 14 WWF biomes.

We will start by loading the occurrence data. You can download the Olson et al. 2001, terrestrial ecoregions directly within speciesgeocodeR using the `WWFlod` function. However, these are very detailed ant this might take some time, so here we will use a slightly simplified version of the bioregions from the Example folder using  `readOGR`.

```{r}
wwf <- readOGR(dsn = "Example_data", layer = "wwf_biomes_simplified")

bomb <- read_csv("Example_data/bombacoideae_occurrences_gbif_clean.csv")%>%
  as.data.frame()

tt <- speciesgeocodeR:::.ReadPoints(bomb, wwf)

tt <- speciesgeocodeR:::.SpGeoCodH(tt, areanames = "biomenames")

#alternative: download the original bioregions
# wd <- getwd()
# wwf <- WWFload(wd) # this will download the wwf ecoregions in the working directory

#Biomes
outp <- SpGeoCod(bomb, wwf, areanames = "biomenames")
```

## 2. Look at the summary and visualization of the classification.

SpeciesgeocodeR can automatically produce a set of summary statistics to help you to get an overview over the data and judge the quality of the classification. 

```{r}
#look at a summary
summary(outp)

#plot results 
plot(outp)
#barchart for each species with the number of records per polygon
plot(outp, type = "species")
#barchart for each polygon with the number of records per species
plot(outp, type = "polygons")
#barchart for each polygon with the number of species
plot(outp, type = "speciesrichness")
#one map per species
plot(outp, type = "mapspecies")
#one map per polygon, occurrences colour-coded by species
plot(outp, type = "mappolygons")
#a map of all records and polygons
plot(outp, type = "mapall")
#a map of unclassified records
plot(outp, type = "mapunclassified")

```


## 3. Write the statistical and graphical summary to the working directory

You can easily write the summary statistics and graphs as .txt and .pdf files to the working directory using the `WriteOut` function.

```{r}
#summary statistics as text file
WriteOut(outp, type = "stats")

#summary graphs as pdf
WriteOut(outp, type = "graphs")



```


## 4. Write the area classification the working directory, in a format suitable for downstream analyses

The `WriteOut` function also includes ready-made formats for common downstream analyses tools.

```{r}
#Nexus
WriteOut(outp, type = "nexus")

#BioGeoBEARS
WriteOut(outp, type = "BioGeoBEARS")

#BayArea
WriteOut(outp, type = "BayArea")

```

## 5. Control the occurrence threshold option of the SpGeoOut function. Which effect do you observe, which fraction seems plausible? (`SpGeoCod`)

You often might want to be a bit more conservative with a species classification. For example it might be not justified to classify a species to a certain area, if only a small fraction of the occurrence records are from this area, especially keeping in mind the issues with data quality. You can therefore specify a minimum fraction of records for a species that need to be present in an area using the `occ.thresh` argument of SpGeoCod.

```{r}
#Biomes
outp2<- SpGeoCod(bomb, wwf, areanames = "biomenames", occ.thresh = 10)
summary(outp2)

outp3<- SpGeoCod(bomb, wwf, areanames = "biomenames", occ.thresh = 90)
summary(outp3)
```

## 6. Now classify species into the bioregions obtained from Infomap bioregions in the last exercise.

You can use any shape file for area classification. It is important to specify which data column of the shape file you want to use via the `areanames` argument. You can get an overview of the data columns in a shape file using the `head` function. You can for example use the shape file obtained from Infomap Bioregions in the last exercise.

```{r}

bior <- readOGR(dsn = "Example_data", layer = "bombacoideae_bioregions")

head(bior@data)

outp3 <- SpGeoCod(bomb, bior, areanames = "bioregio")
plot(outp3, type = "speciesrichness")

```