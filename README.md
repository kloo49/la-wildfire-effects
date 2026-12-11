# Visualizing fire scars from Eaton and Palisades Fire 2025

![Altadena on Jan 8 2025](images/3-altadena-GettyImages-2254374340.jpeg)
*Palisades Fire seen in the business district of Altadena on January 8, 2025 [Lloyd 2026](https://www.nbclosangeles.com/news/california-wildfires/eaton-palisades-fires-rebuilding-images-then-now-la-widlfires/3827252/)*

### About
In recent years, destructive wildfires in California seem to be in the news more frequently. Just last year in 2025, the Los Angeles wildfire made global headlines regarding its strength, ferocity, and difficulty to contain.

Part 1:
We are interested in using Landsat8 bands data to create a false color imagery in order to see fire scars for the Eaton and Palisades fires in Los Angeles in 2025. These were the two most devasting fires for the season. We create a false color map to show the scars. All the analysis is done in notebook `hwk4-task2-false-color-loo.ipynb`.

Part 2:
With these devastating fires, we want to find out what the land cover was before. We use land cover data from the Microsoft Planetary Computer to map and spatially sort land cover use by area. All the analysis is done in notebook `week-9-land-cover-stats-STUDENTS.ipynb`.

### Repo Structure
```
.
├── data
│   ├── fire25_1.gdb                              # CAL FIRE Wildfire Fire Perimeter data
│   └── landsat8-2025-02-23-palisades-eaton.nc    # Landsat8 data
├── images
│   └── 3-altadena-GettyImages-2254374340.jpeg    # Photo of Altadena during the Eaton wildfire
├── land-cover-stats-notes.ipynb                  # Land cover use for Palisades and Eaton wildfire perimeter notes from lecture
├── LICENSE
├── README.md
└── wildfire-false-color-imagery.ipynb            # True and false color imagery analysis in Jupyter notebook format
```

### Data
The data is not housed in this repository due to the file size.
* `fire25_1.gdb`: Fire perimeter data downloaded from [CAL FIRE](https://www.fire.ca.gov/what-we-do/fire-resource-assessment-program/fire-perimeters)
* `landsat8-2025-02-23-palisades-eaton.nc`: Landsat Collection 2 Level-2 collected by the Landsat8 satellite from the [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2#overview)
* 10m Annual Land Use Land Cover (9-class) V2 derived from the ESA Sentinel-2 imagery at 10m resolution from [ESRI](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02#overview)

### References
* “10m Annual Land Use Land Cover (9-Class) V2.” 2023. Esri. https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02#overview.
* Galaz García, C. (n.d.). “19 Land Cover Statistics.” https://meds-eds-220.github.io/MEDS-eds-220-course/book/chapters/lesson-17-raster-wrangling/lesson-17-raster-wrangling.html.
* U.S. Geological Survey. (2025). *Landsat 8*. Microsoft. [Accessed Nov 18, 2026]
* Wallin, Kimberly. (2026). *Fire Perimeters*. California Department of Forestry and Fire Protection. [Accessed Nov 18, 2026]

### Acknowledgements
Author: Kelly Loo\
Intructor: Carmen Galaz García\
Teaching Assistant: Fatiq Nadeem\
Course: EDS 220 - Working with Environmental Datasets
