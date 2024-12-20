##  How to Recreate the Risk Tool
This repository provides a guideline on how to develop a decision support tool for prioritising interventions to mitigate heat stress.
The specific goal is prioritising interventions to mitigate heat stress at the street level, integrating social and environmental factors. The code enables the identification of critical pedestrian streets that connect residential areas to essential service clusters during heat waves. It also uses key environmental metrics, including Physiological Equivalent Temperature (PET) and shade coverage, and combines these factors to generate a prioritisation score. This score highlights streets that require urgent intervention to address heat stress effectively. 

In the following sections, we outline the key concepts, provide a step-by-step guide for running the code, and offer recommendations for scaling up the methodology. 

## Core Concepts

### Environmental Factors 
In this model, environmental factors focus on weather related features, since these are central in establishing the preconditions necessary to experience heat stress. 

**Physical Equivalent Temperature (PET):**
The Physiological Equivalent Temperature (PET) is a critical metric for assessing heat stress. PET represents a complex model that accounts for the human body's regulatory physiological processes and the meteorological parameters influencing heat exchange. Beyond air temperature, factors such as humidity, wind speed, and other variables that affect the body's heat dissipation play a significant role. In this repository, the PET data used is based on an empirical regression model proposed by Koopmans et al. (2020), providing a practical and scalable foundation for heat stress analysis.

**Shade:**
Shade is a critical concept related to heat stress, as it directly influences the thermal comfort of individuals in outdoor environments. In this repository, shade data serves as a core component of the heat stress prioritisation tool and is represented as the weighted coverage (both natural and artificial) percentage throughout the day. The definition and calculation of shade is adapted from [Shady Amsterdam Project](https://github.com/jsscmnhn/shady_amsterdam/tree/main). Based on the hourly simulation result, the final index employs a weighted curve that factors in the sun’s position and air temperature. This approach captures both the spatial distribution of shade and its variation over the day, ensuring a comprehensive assessment of shade availability. 

### Modelled Pedestrian Intensity
The concept of modelled pedestrian intensity represents the streets most critical for residents to walk to nearby essential services cluster during heat waves. This model uses 100x100-metre census data, assigning residents to starting points within each grid, while excluding tourists and non-registered individuals. 

**Shortest Path:** 
The shortest path in this model reflects pedestrian preferences for routes that minimise distance and complexity. Research shows that pedestrians prefer the shortest paths, followed by those with fewer turns (Basu et al., 2024), and are drawn to routes that appear more direct (Salazar Miranda et al., 2021).  Therefore, this model applies a 30-metre penalty for turns to account for the cognitive and physical effort involved in navigating complex routes. This method ensures a more realistic and practical representation of pedestrian movement patterns to capture the most critical streets. 

### Essential Service Clusters
Essential service cluster is a concept used to identify places that people would 'need' to visit even during a heat wave, serving as the key destinations in the pedestrian intensity model. 

**Everyday Services:**
The essential services, or relevant points of interests, predominately contain various food related stores such as supermarkets, malls and butchers. On the other hand, they also contain services such as pharmacies and chemists which can provide other health related products. Exactly what services are counted can be changed based on the local context and needs, which is elaborated on in the scaling section of this documentation. 

**DBSCAN:**
This model applies DBSCAN (Density-Based Spatial Clustering of Applications with Noise) to identify the essential service clusters with the relevant service points. DBSCAN is a clustering algorithm that identifies groups of spatially close points without predefined cluster sizes. It uses two parameters: the *minimum number of neighbours* needed and the *max distance between two points* to be considered neighbours.

## Data Inputs 

This section outlines where various data sources come from, and open access alternatives if needed.

### Amsterdam Municipality

External to the code.

Name: **GemeenteAmsterdam.geojson**

This data shows the municipal boundaries of Amsterdam. The file is stored on the Github.

### Network Data 
Directly in the code 

Name: **Network_Amsterdam.geojson**

The network data is pulled from osmnx. The network considered is specifically for walking. The code to pull the network is integrated into each script, and the data can thus be pulled directly. If the bounding box and area considered is changed, make sure that this is changed across all scripts for consistency. 

### Location Essential Services 
Directly in the code. 

Name: **POIs.geojson**

The locations are also pulled directly from osmnx through the different tags set. Both tags and area are defined in the code, so there is no need to consider this unless either area or tags should be changed. 

### Building Location and Residential Units 

External to the code. 

Name Buildings: **buildings.gpkg**
Name Residential Unit: **residential_units.gpkg**

This data is extracted from the BAG data set. This data exists for the whole Netherlands and contains both the location of building and the nuber of residential units in the buildings. The data can be found on [pdok](https://service.pdok.nl/lv/bag/atom/bag.xml). Using Qgis this data was preprocessed to divide into a seperate layer of residential units and buildings. This was then subsequently clipped to the mask of the municipality of Amsterdam.

### Population Distribution 

External to the code. 

Name:  **cbs100x100.gpkg**

This data is taken from the CBS platform which provides information how many people within different demographics live within the 100x100 meter squares. The data can be found on [CBS](https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/geografische-data/kaart-van-100-meter-bij-100-meter-met-statistieken).

### Neighbourhood Boundaries

name: **neighbourhoods.gpkg**

This data countains the boundaries of the various neighbourhoods in Amsterdam. This data is downloaded from [CBS](https://geodata.cbs.nl/files/Wijkenbuurtkaart/WijkBuurtkaart_2023_v2.zip)

### Shade Data 

External to the code. 

Name: **Shade Raster Tiles**

This data is half hourly raster maps of shade patterns in urban areas. The data for Amsterdam came from another project [Shade Calculation Project](https://github.com/jsscmnhn/shady_amsterdam/tree/main/shade_calculation).
To replicate the data source for Amsterdam or another area the steps outlined in the Github of the project should be followed.

### PET 

External to the code. 

Name: **PET Raster Tiles**

This data is a raster dataset which shows, per cell, what the estimated PET is. For the current code the PET layer is provided by the Municipality of Amsterdam. However, the Klimaateffect Atlas provides an open-source alternative which covers the whole Netherlands. Search Perceived Temperature Heat Map on [Klimaateffectatlas](https://www.klimaateffectatlas.nl/nl/kaartviewer).

### Pavement use Case and Material 

External to the code. 

Name: **materialisation.gpkg**

This data is received from Amsterdam municipality and are shape files which show the use case of different roads as well as material. To run the code a similar data set, which shows roads as polygons should be used. If there is no detailed option available, Pdok provides a basic polygon layer which can be used [Basisregistratie Grootschalige Topografie](https://www.pdok.nl/introductie/-/article/basisregistratie-grootschalige-topografie-bgt-)

### Adjustment Curve

External to the code.

Name: **adjustment_curve.csv**

Shade is valued differently at different times since it does not have the same importance across the day. This model uses air-temperature and UV exposure to create the weighted scores. This data file contains the weights to multiply the shade score with at different times of the day. The file for the curve is stored on the Github.