## 0. General Preparation 

### Required libraries 

Please install the following libraries via your package manager (e.g., pip) before running the code: 

|     |     |     |     |     |
| ---- | ---- | ---- | ---- | ---- |
|Osmnx     | Matplotlib |Tqdm    | Collections | Pyrproj    |
| NetworkX | Numpy      |Sklearn | Threading   | Glob       |
| Pandas   | Shapely    |Queue   | Json        | Exactexract|
| Geopandas| Scipy      |Time    | Jenkspy     | Os         |
| Owslib   | Request    |Rasterio| Fiona       | Re         |
| Concurrent | Warnings ||        |     |

### Area of Analysis 

This variable specifies the geographic area for calculations. This repository uses two main ways to pull the area used. This code focuses on Amsterdam, and both mechanisms to pull the area would have to be updated when changing the area.

The scripts primarily use a boundig box in geographic coordinates (WGS84) to defined the area used. For the current code, the bounding box is: 
```python
bbox = [52.43, 52.28, 5.10, 4.74]
```
Script 3_B and 4 use municipal boundaries to limit the area. Thus, if changing the area the file *GemeenteAmsterdam.geojson* should be replaced and the name in the code link should be changed as well.

> [!NOTE]
> Adjust these coordinates if you wish to analyse a different area.

> [!IMPORTANT]
> If the coordinates are changed go through all scripts and check that they are the same everywhere

### Network Type 

The network type variable defines the type of roads to include in your analysis. It can, for example, only look at roads for walking, or include biking and driving as well. You can customise these network settings based on your specific requirements. 

The current script pulls two networks one for the clusters including all types, and one for the other aspects and visualisation which includes only walking. A custom_filter is defined to specifically fetch the pedestrian network. 
```python
G_cluster = ox.graph_from_bbox(bbox = bbox, network_type='all')  

cf = """
     ["area"!~"yes"]
     ["highway"]
     ["highway"!~"motor|proposed|construction|abandoned|platform|raceway"]
     ["foot"!~"no"]
     ["service"!~"private"]
     ["access"!~"private"]
     """

G = ox.graph_from_bbox(bbox = bbox, custom_filter=cf, simplify=False, network_type="walk", truncate_by_edge=True)
```
### Folder Set-up
To make navigating the various files easier the following folder structure should be set up:

1. Set up a main folder, the name can be freely chose. In this document it will from here on be called Main folder.
2. In the Main folder add a folder called "root"
3. Within the "root" folder create three folders named "Inputs", "Masks" and "Outputs"
4. In the "Outputs" folder add one last folder named "sim_results"

>[!IMPORTANT]
> Using the same folder names/capitalisation and locations will allow the scripts to automatically pull the right files

### Download Files
From the github repository dowload the following files and store all of them in the Main folder:
- *1_DBSCAN_Cluster_Calculation.ipynb* 
- *2_A_shortest_path_calculations.ipynb*
- *2_B_population_allocation_simulations.ipynb*
- *2_C_calculate_pedestrian_intensity_per_edge.ipynb*
- *3_A_filter_materialisation_dataset.py*
- *3_B_sonal_statistics_shade+pet.py*
- *4_ Final_Score_Calculation.ipynb*

Also download the following file and store them in the "Inputs" folder:
- *adjustment_curve.csv*
- *GemeenteAmsterdam.geojson*

## 1. Running Clusters 

The purpose of this code is to identify essential service centres as key inputs for the following pedestrian intensity modelling. This approach is based on the assumption that these locations represent services residents need to access, even during extreme heat conditions.  

The process involves fetching selected POIs and calculating distances based on network structure, clustering the POIs using DBSCAN, and filtering the clusters based on specific criteria. This method is inspired by the work of **Geoff Boeing (2018)**. 

### Required Files
- *1_DBSCAN_Cluster_Calculation.ipynb* (Main folder) 

>[!TIP]
> Make sure all files are in the correct folder

### Define Variables 

**Tags in a Cluster:**
This variable defines what tags/features are pulled from Open Street Map to form the essential service clusters. The tags have two components the type of object (e.g. amenity or shop) and then the specific feature it is (e.g. butcher and store). The current code calls as follows: 
```python
tags = {"amenity": ["pharmacy", "doctors"], "shop": ["bakery", "butcher", "dairy", "food", 'grocery', "greengrocer", "supermarket", "chemist"]} 
mall_tags = {"shop": ['mall']}
``` 

**Cluster Size and Distance:**
These parameters control the behaviour of the DBSCAN algorithm: 

The cluster size (minpts) specifies the minimum number of connections a point need to be considered central to the cluster.  
The distance parameter (eps) defines the maximum distance between any two points for them to be considered part of the same cluster. 

The given script uses the following parameters: 
```python
minpts = 3 
eps = 200
```
**Area:** Ensure that area is the same across all scripts

### Run the Scripts 

Core functions: 
1. Set up: Import POIs from OSM and set up a network graph. Clean and attach these POIs to the nearest nodes in the network. 
2. Distance matrix calculation: Compute a network-based distance matrix for clustering. To minimise calculation, all in-between distances of points which exceed the min distance are set to 0 so that they are not dropped. Simultaneously, to prevent amenities attached to the same node to have a 0 value in distance these are set to a small non-zero value. 
3. Clustering: Use DBSCAN algorithm to cluster the relevant nodes with the distance matrix in step 2. Final POIs with their assigned cluster labels, including those marked as invalid (-1). 
4. Cluster validation: Filter clusters to ensure they meet specific requirements (e.g., containing a supermarket and either a pharmacy or a chemist). 
5. Geospatial Data Creation: Generates convex hull polygons for valid clusters. 
6. (Option) Visualisation: Plot the network and clusters 

Where to store the output: 
- **1_Essential_Service_Clusters.geojson**: This file contains the the valid essential service clusters as polygons. It is stored as a GeoJSON in the "Outputs" folder and used as input for the *2_Modelled_Pedestrian_Intensity.ipynb* script 
- **1_Display_Clusters.geojson**: This file contains all service clusters but edited to wrap around buildings to make them more prominent on a map. It is stored as a GeoJSON in the "Outputs" folder.

> [!NOTE]
> The script is annotated to be able to follow the approach throughout the code

### Explain Output 

The final output of this section are polygons representing the boundaries of each valid essential service cluster. They are considered as key destinations for residents even in extremely hot days.

|Column Name|Explanation|
| ---- | ---- |
|Geometry     | The coordinates which form the cluster |


## 2. Running Modelled Pedestrian Intensity 

The goal of this script is to identify which roads are the most important for various residents to reach an essential service cluster. The code operates under the assumption that people will choose the shortest path from their home location to the essential services, when considering a minor penalty for turns. Moreover, the code assumes that randomly allocating citizens to houses in a 100x100 square will not greatly change the importance of various road segments. 

### Files Needed: 
- *2_A_shortest_path_calculations.ipynb* (Main folder)
- *2_B_population_allocation_simulations.ipynb* (Main folder)
- *2_C_calculate_pedestrian_intensity_per_edge.ipynb* (Main folder)

Download the following file and store them in the "Inputs" folder:
- *cbs100x100.gpkg* 
- *residential_units.gpkg* 
- *buildings.gpkg*
- *neighbourhoods.gpkg*

The following file should allready be in the "Outputs" folder:
- *1_Essential_Service_Clusters.geojson* (Output Step 1)

>[!TIP]
> Make sure all files are in the right folder

### Define Variables 

**Area:** Ensure that area is the same across all scripts

### Run the Scripts 

Core Steps: 
- Script: *2_A_shortest_path_calculations.ipynb*
1. Clusters to Network: Initally all clusters are overlayed with the network so that people can be routed to the nearest cluster in the network.
2. Filter Buildings: Buildings are filtered so only the once with a living function are included.
3. Find Nearest Cluster: The 5 nearest essential service cluster to a building are identified using euclidean distance.
4. Calculate shortest path: The length of the path from each building to the 5 nearest essential service cluster is calculated using a network analysis. However, a 30m penalty is given for any turn over 135 degrees. The shortest option is selected.
- Script: *2_B_population_allocation_simulations.ipynb*
5. Find Population Squared: Overlay residential unit data with CBS square data to exclude any squares with no residential function.
6. Running Simulations: Due to randomness multiple simulations of population distributions are run showing various realities possible.
     - First the population in the squares is divided over the residential units that overlay with the squares. Here we take into account the number of single households with a minimum households size of 1 and a maximum of 6. For about 2% of the cases we fall back to random allocation or allocate a static number of 2 (average household size) due to data inconsistencies.
     - Based on this we divide the population in age groups based on the data stored in the cbs census data.
     - Based on the shortest path stored, we calculate the pedestrian intensity per edge including details on the age groups and source neighbourhoods
- Script: *2_C_calculate_pedestrian_intensity_per_edge.ipynb*
7. Final score: The population data combines the shortest paths from buildings to calculate per edge how many people would use it for each simulation. The various simulaitons are added together and then divided for a final score.

Where to store the output:
- **building_shortest_path_to_cluster.xlsx**: This output links the shortest path to a service cluster to a building and is used in script 2_B. It is stored in "Outputs".
- **edge_population_simulation_{sim + 1}.xlsx**: This output simulates several random population allocation to various residential units and is used in 2_C for the final score. It is stored in "sim_results".
- **2_modelled_pedestrian_intensity.gpkg**: This output is the final modelled intensity numbers per edge in the walking network. They are stored in a geo-package in the "Outputs" folder and used as input for the *4_ Final_Score_Calculation.ipynb* script. 

> [!NOTE]
> The script is annotated to be able to follow the approach throughout the code

### Explain Output

The final output of this section shows how many people would likely need a specific street segment to reach an essential service cluster. Thus, the number is a modelled estimate of pedestrian intensity when considering shortest path and this one specific goal. It is important to remember that the number will never reflect the real use count of the street.

|Column Name|Explanation|
| ---- | ---- |
|u    |  This is one of the merge columns with other data sets |
|v    |This is one of the merge columns with other data sets |
|pop    | The total estimate of people which would need this road|
|buurtcode| Which neighbourhoods the road services |
|young_pop_pct  | The percentage of the estimated population which is under 18 |
|old_pop_pct | The percentage of the estimated population which is over 65 |
|pop_unknown_pct    | The percentage of people that cannot be classified in an age group |

## 3. Running Shade and PET 

For this code we generate an average value across a road polygon to associate with the road segment. While the calculation is only for walking paths, the current average does not show the variations along the specific segment.  

### Files Needed: 
- *3_A_filter_materialisation_dataset.py* (Main folder)
- *3_B_zonal_statistics_shade+pet.py* (Main folder)

Download the following file and store them in the "Inputs" folder:
- *materialisation.gpkg* 
- *Shade Raster Files* (become *merged.vrt*)
- *PET Raster Files* (become *merged.vrt*)
- *adjustment_curve.csv*
- *GemeenteAmsterdam.geojson*

>[!TIP]
> Make sure all files are in the right folder

### Define variables 

**Area:** Ensure that area is the same across all scripts

In addition, this code introduces two filter based on the data used. With different data sets these should be adjusted.

**Path_filter** = chooses polygons which have a specific use scenario

**Road_type_filter** = filters for materials on road types which are associated with walking 

### Run the Scripts 
The script is separated into two parts. First, the filtering of the municipal materialisation dataset, and second the zonal statistics. 

Core processes:

- Script: *3_A_filter_materialisation_dataset.py*
1. Select relevant polygons: Initially the polygon file is filtered for polygons associated with walking. The relevant polygons are stored as their own dataset.
2. Clip raster: The polygons are used to clip the raster layers of PET and Shade to the relevant size. This process is done in QGIS. 
    > Our experience is that converting the walking polygons to a raster of the same specifications as the input raster, and then using the raster calculator to multiply the input datasets by the filter materialisation raster gives the most predictable results and is more efficient than using a clip function.
3. The resultant files should be placed in "Masked" as .tif files. Then, use QGIS to create a virtual raster .vrt file with each (masked) dataset as a separate band. The PET dataset should be the last band. This file should be stored as _merged.vrt_ in the "Masked" folder.

- Script: *3_B_zonal_statistics_shade+pet.py*
4. Zonal statistis: The road network is pulled into the script and a 10-meter buffer is generated around each road segment. Then the zonal statistics (average score) is calculated across the area.
5. Final Score: For PET this average is linked to the road segment. For the Shade data the zonal statistic of each half an hour is multiplied by the adjustment curve and then summed for a final weighted score across the day.
    > Be aware of the code that generates the time columns. The number of hours and the granularity (half hours y/n) should be the same as that of the input datasets. Also set the correct band number for the PET data.
6. Treshold score: To create the necessary score for the treshold the unajusted score per hour, between 11 and 17, is added together and the divided by number of data points for a percentage shade covered. 

Where to store the output: 
- **filtered_materiaisation.gpkg**: This file contains the polygons meant for walking. It is stored as a geo-package in the "Masks" folder and is used for further QGIS processing. 
- **zonal_stats.geojson**: This file contains the zonal statistic average for the buffers around the road network. It is temporarely stored as a GeoJSON in "Outputs" folder and reused for the same script.
- **edges_zonalstats.gpkg**: This file contains the zonal statistic average for the buffers however linked to the road segments in the network. It is temporarely stored as a GeoJSON in "Outputs" folder and reused for the same script.
- **3_Shade+PET.gpkg**: This file contains the final average score for PET and Shade per road segment. It is stored as a GeoJSON in the "Outputs" folder and used as input for the final script *4_ Final_Score_Calculation.ipynb*.

> [!NOTE]
> The script is annotated to be able to follow the approach throughout the code

### Explain Output 

The final output of this score shows the average PET score across the polygons associated with a specific road segment through 'PET'. It also shows the raw average shade score for a street segment every 30 min. The adjusted shade score per 30 min and the final adjusted sum score for a road segment across all hours. Lastly, it shows the average shade percentage of a road between 11 and 17. These numbers can be used for various temporal shade calculations and estimations.

|Column_Name|Explanation|
| ---- | ---- |
|u    | This is one of the merge columns with other data sets |
|v    |This is one of the merge columns with other data sets |
|0900...2000     | These columns show the average percentage of sun exporsured for a street segment (between 0 and 1)|
|sum_adjusted     | This column shows the final shade score of a street consideirng the adjustemtn score (between 0 and 20)|
|avg_exposure_percent | This score shows the average sun exposure of a street between 11 and 17 (between 0 and 1) |
|avg_shade_percent | This score shows the average shade coverage of a street between 11 and 17 (between 0 and 1) |
|PET    | This score shows the average PET of a line segment |
|geometry     | The geometry attached to the different line segements |

## 4. Running Final Calculation 

This script calculates a final score across multiple variables. Of course, the script is limited in which scores it can include and how they are combined. Thus, the output is only a guideline rather than an absolute consistent value. 

### Files Needed 
*4_ Final_Score_Calculation.ipynb* (Main folder)

Download the following file and store them in the "Inputs" folder:
- *GemeenteAmsterdam.geojson*

The following file should allready be in the "Outputs" folder:
- *2_modelled_pedestrian_intensity.gpkg*: (Output script 2)
- *3_Shade+PET.gpkg*: (Output script 3) 

>[!TIP]
> Make sure all files are in the right folder

### Define Variables 

**Area:** Ensure that area is the same across all scripts

### Run the Scripts 

Core functions:
1. Combine datasets: The code initially pulls both the shade/pet data set and pedestrian intensity and merges them on the road network pulled from osmnx, based on the u and v column.
2. Thresholds: The script generates various new columns for the relevant threshold with a score of 0 or 1. Namely, for shade percentage of 40%, PET under 35.
3. Selecting risky streets: Using these thresholds, the script selects for streets with less than 40% shade and a PET of over 35 degrees. 
4. Risk score: For streets which are at risk, the script calculates a final risk score by combining the normalised shade and PET score of the streets. 
5. Prioritisation of streets: The code further uses the modelled pedestrian flow, which is set to 0 if the street is not at risk, to prioritise. It selects for the top 4% most busy streets in Amsterdam. 

Where to store the output: 
- **4_Final_Heat_Risk_Score.geojson**: This output contains the final score of every street in Amsterdam. It is stored as a GeoJSON in the "Outputs" folder.

> [!NOTE]
> The script is annotated to be able to follow the approach throughout the code

### Explain Output 

The output of this code is a combination of scores which can guide investment. It shows the risk score of a street, and excludes streets which are currently okay. It also shows investment by filtering risky streets by their busyness score showing the top 4%.

The following table explains the most important columns. The data set also contains several columns from earlier datasets explained above.

|Column_Name|Explanation|
| ---- | ---- |
|u    | This is one of the merge columns with other data sets |
|v    |This is one of the merge columns with other data sets |
|shade_tresh   | This column is 1 if the shade percentage is less than 40%, otherwise 0 |
|PET_tresh  | This column is 1 if the PET is above 35 degrees, otherwise 0 |
|Final_score_all  | This score is the combined normalised score of PET and Shade if threshold scores are 1|
|busy_after_crit | This percentage shows in what percentile a streets business score falls, if all 'good' (shade > 40% and PET < 35 degrees) streets are set to 0|
|geometry     | The geometry attached to the different line segements |