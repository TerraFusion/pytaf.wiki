This document explains how to use pytaf for developing your Python application.

Pytaf has been developed for TerraFusion data products. However, it can be used for any swath-like data. It accepts two pairs of source and target latitude and longitude and source value. It returns target values that are re-sampled to match target latitude and longitude dimension. 

# Load Package

Once pytaf is installed, you can use it by importing the package at the beginning.
```
import pytaf
```

# High Level Functions

These high level functions accept both 1D and 2D latitude and longitude pairs. If 1D lat/lon are provided, they will be converted into 2D internally before they are sent to C functions.

## resample_n

  This function picks the nearest neighbor pixel within the radius.

## resample_s

  This function calculates weighted average value from neighboring pixels. If you re-sample data from high resolution (e.g., MISR) to low resolution (e.g., CERES), you must use this function.

# Low Level Functions

  The low level functions have 1-to-1 relationship with C functions.
