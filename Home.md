# Guide to the ACRG repository

This wiki is a guide to the following questions:

1. What is in this repo?
2. How do I set up a new domain for inversions?

## What is in this repository?

The code for the ACRG's inverse modelling system, RHIME, can be found in the [`openghg_inversions`](https://github.com/openghg/openghg_inversions) repository. `openghg_inversions` is where the code is stored for running HBMCMC inversions, as well as post-processing the data into different formats (such as the PARIS format, for use in [`fluxy`](https://github.com/openghg/fluxy)). `openghg_inversions` runs using functions from the [`openghg`](https://github.com/openghg/openghg) repository. `openghg` contains code for converting input data - observations, footprints, boundary conditions and fluxes - into 'standardised' formats, for easy use in forward and inverse modelling, and also provides functions for analysis of these datatypes. 

The ACRG has also developed code to generate much of this raw data that is required to run inversions. This includes creating prior fluxes, boundary conditions and country masks. This repository contains lots of the code to do this, as well as some legacy code from the pre-openGHG setup. This wiki will describe what is in this repository and how to use it, and also outlines the steps needed to set up a new inversion domain. 

### `BC`

This folder contains functions to create boundary condition 'curtain' files from various sources. These can be standardised directly into `openghg`, using the `standardise_bc` function. Options include:

- `BC_CAMS.py` contains functions to create boundary conditions from ECMWF [CAMS data](https://www.ecmwf.int/en/forecasts/dataset/cams-global-reanalysis). The raw data is stored in the shared area on Blue Pebble, and this functions reads it in to make netCDF boundary conditions. 
- `BC_py12box.py` creates boundary conditions from the [AGAGE 12-box model](https://github.com/mrghg/py12box_agage)
- `make_mean_baseline_obs_BC.py` creates boundary conditions based on data from Mace Head, when the wind direction is from the 'clean sector' (180 to 300 degrees). 
- `MOZART.py` and `MOZART_BC.py` create boundary conditions from [MOZART](https://www2.acom.ucar.edu/gcm/mozart), NCAR's Model for OZone and Related chemical Tracers. 
- `climatology.py` contains helper functions to add climatology to boundary conditions, and `timevarying_BC.py` does similarly. 

### `config`

This is a folder containing setup and config files for the repository. Once this has been setup correctly (by copying the `paths_default.yaml` file to `/acrg/config/paths.yaml` and replacing it with system-specific values), this folder should not be touched!

### `grid`

This contains a number of helper functions for working with data on a latitude-longitude grid, including functions to coarsen a grid, regrid one grid to another, or determine the areas of cells in a grid. 

### `hbmcmc`

This contains the old HBMCMC inversion code. This has largely been superceded by the code in `openghg_inversions`. 

### `name`

This folder contains a mixture of various functions, covering fluxes, basis functions, and footprints. 

- `basis_functions.py` contains functions to generate basis functions for boundary conditions, code to create QuadTree basis functions across a domain (which is now in `openghg_inversions`) and basis functions for the TDMCMC inversion, which is no longer used. 
- `emissions_helperfuncs.py`is used to create emissions files from varying sources, including [GFED](https://www.globalfiredata.org/), [EDGAR](https://edgar.jrc.ec.europa.eu/), [NAEI](https://naei.energysecurity.gov.uk/), UKGHG, [US EPA](https://www.epa.gov/ghgemissions/sources-greenhouse-gas-emissions), [JULES](https://jules.jchmr.org/) and a number databases of methane emissions. These can be split down by sector where the data is available (e.g. EDGAR). This file also contains code to nest one dataset (e.g. for the UK) inside another (e.g. the entire EUROPE domain), scale emissions, and combine multiple datasources. 
- `flat_flux_box_model_pop.py` contains a function to create flat emissions across a domain, with the total emissions corresponding to the AGAGE 12-box model global emissions scaled by the population within the domain. 
- `flux.py` contains a function to save a general flux array to netCDF format. 
- `name.py` contains functions to do with footprints and other spatial data. This includes reading and loading files, combining and merging datasets, extracting a sensitivity matrix from raw files, and plotting. Much of this functionality is now in the `openghg_inversions` repository. 
- `process.py` and `process_HiTRes.py` both contain functions to process raw NAME output files into footprint files. These have now been moved into the [`NAME_processsing`](https://github.com//ACRG-Bristol/NAME_processing) repository.
- `topog.py` reads NAME topography files.  

### `obs`

This folder contains data and scripts to pull observational data from GCWerks and other sources, and process it into a standardised form. This has since been superceded by the `openghg` repository. 

### `paris_formatting`

Code for formatting inversion outputs into the `PARIS` output format, for use in `fluxy`. This functionality has been merged into `openghg_inversions`. 

### `satellite`

Code for processing and analysing data from satellites such as TROPOMI and GOSAT, or column data from the TCCON network. 

### `scripts`

Largely scripts to run inversions for the PARIS project. 

### `tdmcmc`

Fortran code used to run the TDMCMC inversions. 

### `time`

Some useful functions to help with standardising timeseries data.

### other files

- `convert.py` contains some useful functions for handling data, most of which are also in `openghg_inversions/convert.py`. 
- `countrymask.py` contains the code to create a countrymask for a new domain, using the [Natural Earth](https://www.naturalearthdata.com/) database. There are also functions for using and manipulating country codes. 
- `make_InTEM_outer_regions.py` has a function to create an `outer_regions` file for `openghg_inversions` from a UKMO file. 
- `make_landsea.py` creates a land-sea file (used in `openghg_inversions`) from an existing countryfile. 
- `utils.py` has some other functions that may come in useful, such as combining datasets with different resolutions and opening/compressing files. 

## Doing an inversion in a new domain

This section outlines the key steps to running an inversion in a new domain. 

1. Make sure the domain definition is in the `openghg_defs' repository, and that the sites and species used are also defined. 
2. Ensure that the relevant country file exists (these are generally in `/group/chem/acrg/LPDM/countries`). If you need to make a new countryfile, use the code in `countrymask.py`. For inversions, you may also need a land-sea file (see `acrg/make_landsea.py`) and an outer regions file (`acrg/make_InTEM_outer_regions.py`). 
3. Make a suitable prior flux file for your domain. This could be done from EDGAR, or any of the other data sources in `name/emissions_helpfuncs.py`, or just a flat prior (e.g. `name/flat_flux_box_model_pop.py`). 
4. Make appropriate boundary conditions for your domain. There are a number of options for this in the `BC` folder. 
5. If you are using a countryfile with new regions, or intend to make custom region groupings (such as NorthWest Europe), modify the `configs/regions_info.json` file in the `fluxy` repo, and the `paris_regions_dict` in `openghg_inversions/postprocessing/countries.py`. 

