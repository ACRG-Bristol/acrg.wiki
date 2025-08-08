# ACRG repository wiki

1. What's in this repo
2. How to set up a new inversion domain


## What is in this repository?

The code for the ACRG's inverse modelling system, RHIME, can be found in the [`openghg_inversions`](https://github.com/openghg/openghg_inversions) repository. `openghg_inversions` is where the code is stored for running HBMCMC inversions, as well as post-processing the data into different formats (such as the PARIS format, for use in [`fluxy`](https://github.com/openghg/fluxy)). `openghg_inversions` runs using functions from the [`openghg`](https://github.com/openghg/openghg) repository. `openghg` contains code for converting input data - observations, footprints, boundary conditions and fluxes - into 'standardised' formats, for easy use in forward and inverse modelling, and also provides functions for analysis of these datatypes. 

The ACRG has also developed code to generate much of this raw data that is required to run inversions. This includes creating prior fluxes, boundary conditions and country masks. This repository contains lots of the code to do this, as well as some legacy code from the pre-openGHG setup. This wiki will describe what is in this repository and how to use it, and also outlines the steps needed to set up a new inversion domain. 

### BC

This folder contains functions to create boundary condition 'curtain' files from various sources. These can be standardised directly into `openghg`, using the `standardise_bc` function. Options include:

- Boundary conditions from [CAMS data](https://www.ecmwf.int/en/forecasts/dataset/cams-global-reanalysis), from the ECMWF. The raw data is stored in the shared area on Blue Pebble, and this functions reads it in to make netCDF boundary conditions. 
- Boundary conditions from the [AGAGE 12-box model](https://github.com/[mrghg/py12box_agage](https://github.com/mrghg/py12box_agage)
- Boundary conditions based on data from Mace Head, when the wind direction is from the 'clean sector' (180 to 300 degrees). 
- Boundary conditions from [MOZART](https://www2.acom.ucar.edu/gcm/mozart), NCAR's Model for OZone and Related chemical Tracers. 

### config

This is a folder containing setup and config files for the repository. Once this has been setup correctly (by copying the `paths_default.yaml` file to `/acrg/config/paths.yaml` and replacing it with system-specific values), this folder should not be touched!

### grid

This contains a number of helper functions for working with data on a latitude-longitude grid, including functions to coarsen a grid, regrid one grid to another, or determine the areas of cells in a grid. 

### hbmcmc

This contains the old HBMCMC inversion code. This has largely been superceded by the code in `openghg_inversions`. 

### name

This folder contains a mixture of various functions, covering fluxes, basis functions, and footprints. 

- `basis_functions.py` contains functions to generate basis functions for boundary conditions, code to create QuadTree basis functions across a domain (which is now in `openghg_inversions`) and basis functions for the TDMCMC inversion, which is no longer used. 
- `emissions_helperfuncs.py`is used to craete 

### obs
### paris_formatting
### satellite
### scripts
### tdmcmc
### time
### other files