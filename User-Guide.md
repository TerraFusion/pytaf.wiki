- [User Guide](#User-Guide)
  * [Load Package](#load-package)
  * [High Level Functions](#high-level-functions)
    * [resample_n](#resample_n) 
    * [resample_s](#resample_s)
  * [Low Level Functions](#low-level-functions)

This document explains how to use pytaf for developing your Python application.

Pytaf has been developed for TerraFusion data products. However, it can be used for any swath-like data. It accepts two pairs of source latitude & longitude and target latitude & longitude. It also accepts source data value that matches source latitude & longitude dimensions. It returns target datavalues that are re-sampled to match target latitude & longitude dimension. 

# Load Package

Once pytaf is installed, you can use it by importing the package at the beginning.
```
import pytaf
```

# High Level Functions

  These high level functions accept both 1D and 2D latitude and longitude pairs. If 1D lat/lon are provided, they will be converted into 2D internally before they are sent to C functions. After processing is done by C functions, the function will return target value. If 1D lat/lon are used as target, the return target value will be 1D array. For 2D target lat/lon, 2D array will be returned.

  If 3 or more dimension variables are passed arguments, these functions will print error message and return None for target values. Please reshape high dimensional arrays before you run the functions.

## resample_n

  This function picks the nearest neighbor pixel within the radius. It requires 6 arguments.

1. source latitude
2. source longitude
3. target latitude
4. target longitude
5. source data values
6. radius
  
  The radius value (maxR) is used as follows in the [reproject.c](https://github.com/TerraFusion/pytaf/blob/master/reproject.c) code:
```
	const double earthRadius = 6367444;
	double maxradian = maxR / earthRadius;

	double blockSizeRadian = maxradian;
	if(maxR < 1000) {
		blockSizeRadian = 1000 / earthRadius;
	}
```
 In the above code, the unit of 6367444 is in meters.

## resample_s

  This function calculates weighted average value from neighboring pixels that lie within the radius. If you re-sample data from high resolution (e.g., MISR) to low resolution (e.g., CERES), you must use this function.

  This function requires the same 6 arguments that resample_n requires and 2 more.

1. standard deviation
2. number of pixels used
 
The additional arguments must be numpy array and their shape should match source latitude/longitude variable's shape.


# Low Level Functions

  The low level functions have 1-to-1 relationship with C functions. They are called by high level functions. Users do not have to call these directly but advanced users may want to call them.

1. clip
2. find_nn
3. find_nn_block_index
4. interpolate_nn
5. interpolate_summary

For example, calling resample_s() will call both find_nn_block_index() and interpolate_summary(). 
See [pytaf.pyx](https://github.com/TerraFusion/pytaf/blob/master/pytaf.pyx) code to learn the relationship between these wrapper functions and C code.

