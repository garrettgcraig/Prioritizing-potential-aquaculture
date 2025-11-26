# Prioritizing Potential Marine Aquaculture Sites on the US West Coast

## Overview

This repository contains a geospatial analysis identifying optimal locations for marine aquaculture development within US West Coast Exclusive Economic Zones (EEZs). The analysis evaluates habitat suitability based on sea surface temperature and ocean depth requirements for two commercially viable species:

- **Oysters** (*Crassostrea gigas*)
- **California Mussel** (*Mytilus californianus*)

## Project Structure

```
Prioritizing-potential-aquaculture/
├── aquaculture_analysis.qmd    # Main analysis document
├── data/                        # Data directory (excluded from git)
│   ├── average_annual_sst/      # Sea surface temperature rasters (2008-2012)
│   ├── depth.tif                # GEBCO bathymetry data
│   └── wc_regions_clean.shp     # West Coast EEZ boundaries
├── README.md                    # This file
└── .gitignore                   # Excludes data files from version control
```

## Data Sources

- **Sea Surface Temperature**: NOAA 5km Daily Global Satellite SST Anomaly v3.1 (2008-2012 averages)
- **Bathymetry**: General Bathymetric Chart of the Oceans (GEBCO) 2022 Grid
- **EEZ Boundaries**: Marine regions dataset from MarineRegions.org
- **Species Requirements**: Temperature and depth tolerances from [SeaLifeBase](https://www.sealifebase.org/)

## Methods

The analysis workflow includes:

1. **Data Processing**
   - Stack and calculate mean annual SST from 2008-2012 rasters
   - Convert temperature from Kelvin to Celsius
   - Crop and resample bathymetry data to match SST resolution and extent
   - Verify CRS alignment across all datasets

2. **Suitability Analysis**
   - Implement generalizable function with parameters for temperature range, depth range, and species name
   - Reclassify rasters to identify suitable locations (binary: 1 = suitable, 0 = unsuitable)
   - Apply map algebra to find areas meeting both temperature AND depth criteria
   - Calculate total suitable area per EEZ region

3. **Visualization**
   - Generate maps with proper legends, scale bars, and north arrows
   - Use colorblind-friendly palettes
   - Create comparative visualizations across species and regions

## Requirements

### R Packages

```r
library(terra)      # Raster data processing
library(sf)         # Vector data handling
library(tidyverse)  # Data manipulation and visualization
library(here)       # File path management
library(viridis)    # Accessible color palettes
library(ggspatial)  # Map elements
library(maps)       # US state boundaries
```

### Species Parameters

**Oysters (*Crassostrea gigas*)**
- Temperature: 11-30°C
- Depth: 0-70 meters

**California Mussel (*Mytilus californianus*)**
- Temperature: 8.6-14.3°C
- Depth: 0-30 meters

## Usage

1. Clone this repository
2. Download required data files (see Data Sources) and place in `data/` directory
3. Open `aquaculture_analysis.qmd` in RStudio
4. Render the document to HTML or PDF

## Outputs

- **PDF Report**: Comprehensive analysis with maps, tables, and interpretations
- **Suitability Maps**: Visual representations of suitable aquaculture zones
- **Area Calculations**: Quantitative assessment of suitable habitat by EEZ region

## Author

Garrett Craig

## License

This project was created for educational purposes as part of EDS 223: Geospatial Analysis & Remote Sensing.

## Acknowledgments

Analysis framework and assignment design by EDS 223 instructional team.