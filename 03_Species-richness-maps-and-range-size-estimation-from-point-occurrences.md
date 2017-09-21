## Background
Patterns of species richness and occurrence density are relevant information for study design, to communicate study results or to check data quality in any multi-species occurrence dataset. Species distributions can be estimated with a large array of methods, but in some cases a rough and quick estimation of species ranges is more suitable. The extent of occurrence based on convex hulls is used in conservation and macroecology to approximate species' ranges.

## Outcomes
After this exercise you will be able to:
1. Visualize species richness patterns and occurrence record density in a quick and efficient way.
2. Estimate species distribution ranges based, and create polygons of species distributions.

## Exercise
For this exercise we will use the Bombacoideae dataset ("bombacoideae_occurrences_gbif.csv") as example, but you are welcome to use own data instead.

1. Load the example data (we will use "bombacoideae_occurrences_gbif.csv"), and visualize the coordinates on a map. (`read_csv`, `ggplot`, `geom_point`)
2. Visualize the number of occurrence records and the number of species in a regular-size grid. (`RichnessGrid`)
3. Now use the cleaned dataset from the last exercise (or the "bombacoideae_occurrences_gbif_clean.csv" from the example folder). (`RichnessGrid`)
4. Estimate the range for each species using a convex hull. Write the range maps to the working directory as ESRI-shape files. (`CalcRange`, `CalcRangeSize`, `RangeRichness`)
5. Visualize species richness per grid cell based on the range polygons. (`ggplot`, `geom_ppoint`)

## Library setup
You will need the following R libraries for this exercise, just copy the code chunk into you R console to load them. You might need to install some of them separately.

```{r}
require(speciesgeocodeR)
require(raster)
require(proj4)
require(tidyverse)
library(rgdal)
```

# Solutions

## 1. Load the example data (we will use "bombacoideae_gbif.csv"), and visualize the coordinates on a map

We will load the example dataset, which is a raw dataset of occurrences as obtained from GBIF and then plot the records on a map. Visualizing the data on a map can be extremely helpful to understand potential problems and to identify problematic records.

```{r}
#load data
bomb.raw <- read_csv("Example_data/bombacoideae_occurrences_gbif.csv")

#visualize
wm <- borders("world", colour="gray50", fill="gray50")
ggplot() +
  coord_fixed()+
  wm +
  geom_point(data = bomb.raw, aes(x = decimalLongitude, y = decimalLatitude),
             colour = "darkblue", size = 0.5)
```

## 2. Visualize the number of occurrence records and the number of species in a regular-size grid.

Visualizing occurrence record density and species richness patterns are an easy way to gauge data quality and spot major sampling biases. For a quick view a latitude/longitude based raster is mostly alright. You can use the `RichnessGrid` function to calculate the number of species per grid cell.

```{r}
#create the rasters
spnum <- RichnessGrid(bomb.raw, res = 1, type = 'spnum')%>% #change type to "abu" for the number of occurrences
  rasterToPoints()%>%
  as_data_frame()

#plot
wm <- borders("world", colour="gray90", fill="gray90")
ggplot() +
  coord_fixed()+
  wm +
  geom_raster(data = spnum, aes(x = x, y = y, fill = layer))+
  scale_fill_gradient2(low= "grey", mid = "green", high = "red")+
  theme_bw()

```

You can now easily see that there seems to be a problem with occurrences assigned to zero latitude and longitude. Let’s have a look at the cleaned file.

```{r}
bomb.cl <- read_csv("Example_data/bombacoideae_occurrences_gbif_clean.csv")

#calculate species number
spnum <- RichnessGrid(bomb.cl, res = 1, type = 'spnum')%>% #change type to "abu" for the number of occurrences
  rasterToPoints()%>%
  as_data_frame()

#plot
wm <- borders("world", colour="gray90", fill="gray90")
ggplot() +
  coord_fixed()+
  wm +
  geom_raster(data = spnum, aes(x = x, y = y, fill = layer))+
  scale_fill_gradient2(low= "grey", mid = "green", high = "red")+
  theme_bw()

```

This looks much better! However there are huge gaps in sampling that will make further analyses difficult. We can use convex hull based ranges to fill these gaps (this is only suited for some analyses however, because we assume that species occur continuously throughout the convex hull!). Note also that convex hulls are not easily defined for spherical space and can only be used with some restrictions, most notably species cannot span more than 180 degrees longitude, so we have to exclude these species first

## 4. Estimate the range and range size for each species using a convex hull.

```{r}
#identify widespread species
inp <- split(bomb.cl, f = bomb.cl$species)
test <- lapply(inp, function(k){SpatialPoints(k[,2:3])})
test <- lapply(test, "extent")
test <- lapply(test, function(k){(k@xmax + 180) - (k@xmin +180)})
test <- unlist(lapply(test, function(k){k >= 180}))
test <- test[test]

#exclude widespread cultivated species
bomb.cl <- filter(bomb.cl, !species %in% names(test))

#calculate ranges
rang.pol <- CalcRange(bomb.cl)
plot(rang.pol)

#write to disk
writeOGR(rang.pol, dsn = "Example_data", layer = "bombacoideae_ranges_gbif", driver = "ESRI Shapefile")
```

5. Visualize species richness per grid cell based on the range polygons
You can easily visualize richness from a multipolygon using the `RangeRichness` function. However, for proper analyses, we need to use an equal area raster instead of a latitude/langitude projection. We will first create an equal area grid and the again use the `RichnessGrid` function to calculate occurrence and species numbers, based on the equal area raster.

```{r}
#projection
behr <- CRS('+proj=cea +lon_0=0 +lat_ts=30 +x_0=0 +y_0=0 +datum=WGS84 +ellps=WGS84 +units=m +no_defs')
#create dummy raster
PROJECT <- project(cbind(c(-180, 180, -180, 180), c(60, 60, -60, -60)), "+proj=cea +datum=WGS84 +lat_ts=30", inv=F)
ROWS <- round((PROJECT[1,2]-PROJECT[3,2])/((PROJECT[2,1]-PROJECT[1,1])/360))
RAS <- raster(nrows=ROWS, ncols=360, xmn=PROJECT[1,1], xmx=PROJECT[2,1], ymn=PROJECT[3,2], ymx=PROJECT[1,2])
projection(RAS) <- "+proj=cea +datum=WGS84 +lat_ts=30"
dummy.ras <- RAS

#reproject range polygons
rang.pol.behr <- spTransform(rang.pol, behr)

#create richness map
rang.r <- RangeRichness(rang.pol.behr, ras = dummy.ras)%>%
  rasterToPoints()%>%
  as_data_frame()%>%
  filter(layer != 0)

#plot
wm <- borders("world", colour="gray90", fill="gray90")
ggplot() +
  coord_fixed()+
  wm +
  geom_raster(data = rang.r, aes(x = x, y = y, fill = layer))+
  scale_fill_gradient2(low= "green", mid = "yellow", high = "red", midpoint = 7)+
  theme_bw()
```
