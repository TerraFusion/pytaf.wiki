This document explains how to use pytaf for developing your Python application.

Pytaf has been developed for TerraFusion data products. However, it can be used for any swath-like data. It accepts two pairs of source and target latitude and longitude and source value. It returns target values that are re-sampled that matches target latitude and longitude dimension. 

# Load Package
```
import pytaf
```
# High Level Functions

## resample_n

  This function picks the nearest neighbor pixel within the radius.

## resample_s

  If you re-sample data from high resolution (e.g., MISR) to low resolution (e.g., CERES), you must use this function.

# Low Level Functions
