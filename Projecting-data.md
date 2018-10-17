Grid datum definition and transformation is performed by function `projectGrid`. Package `rgdal` is a dependency, therefore, previous installation is needed.

```r
install.packages("rgdal")
```

In the first example we use VALUE station data in the form of a climate4R object (included in package transformeR).

```r
library(transformeR)
data("VALUE_Iberia_pr")
```
For an overview of the spatial shape of this data we can extract the coordinates of the object (with `getCoordinates`) and plot them:

```r
plot(getCoordinates(VALUE_Iberia_pr))
```
![](http://meteo.unican.es/work/geoprocessoR/wiki/figs/projectGrid1.png)

This object has a defined projection:

```r
attributes(VALUE_Iberia_pr$xyCoords)
## $names
## [1] "x" "y"
## 
## $row.names
##  [1]  1  2  3  4  5  6  7  8  9 10 11
## 
## $class
## [1] "data.frame"
## 
## $projection
## [1] "+proj=longlat +init=epsg:4326 +datum=WGS84 +no_defs +ellps=WGS84 +towgs84=0,0,0"
## 
## $resX
## [1] 0
```

But we want to transform the datum of the object (`new.CRS = "+init=epsg:28992"`)

```r
new <- projectGrid(VALUE_Iberia_pr,
                     new.CRS = "+init=epsg:28992")
plot(getCoordinates(new))
```
![](http://meteo.unican.es/work/geoprocessoR/wiki/figs/projectGrid2.png)

We can perform the same operation for gridded data (e.g. object `EOBS_Iberia_pr`). 

```r
data("EOBS_Iberia_pr")
plot(get2DmatCoordinates(EOBS_Iberia_pr))
```

![](http://meteo.unican.es/work/geoprocessoR/wiki/figs/projectGrid4a.png)


This object has not a standard definition of the projection.

```r
attributes(EOBS_Iberia_pr$xyCoords)
## $names
## [1] "x" "y"
## 
## $projection
## [1] "LatLonProjection"
## 
## $resX
## [1] 0.5
## 
## $resY
## [1] 0.5
```

However, we do know from the data provider that the datum and other projection arguments are: `"+proj=longlat +datum=WGS84 +ellps=WGS84 +towgs84=0,0,0"` as passed to function `CRS` (package `rgdal`). Therefore we give this information to argument `original.CRS` to define the original projection and allow the transformation.

```r
grid <- projectGrid(EOBS_Iberia_pr,
                     original.CRS = "+proj=longlat +datum=WGS84 +ellps=WGS84 +towgs84=0,0,0",
                     new.CRS = "+init=epsg:28992")
plot(get2DmatCoordinates(grid))
```
![](http://meteo.unican.es/work/geoprocessoR/wiki/figs/projectGrid4.png)

In this example we also use package `visualizeR` (function `spatialPlot`) to plot the original and projected data.

```r
require(visualizeR)
spatialPlot(climatology(EOBS_Iberia_pr))
spatialPlot(climatology(grid))
```
![](http://meteo.unican.es/work/geoprocessoR/wiki/figs/projectGrid5.png); ![](http://meteo.unican.es/work/geoprocessoR/wiki/figs/projectGrid6.png)


We might only be interested in defining the projection and not in transforming it:

```r
def_EOBS_Iberia_pr <- projectGrid(EOBS_Iberia_pr,
                     original.CRS = "+proj=longlat +datum=WGS84 +ellps=WGS84 +towgs84=0,0,0")
```