Here are some of the basics for NetCDF and GIS data analysis with python 3.

First, when comes the time for data processing and analysis, a lot of libraries won't work in the base environment. We need to create a virtual environment and I recommend some great libraries that work well for me. 

To create a virtual environment in Anaconda:
1. Open Anaconda Prompt and type those lines
>> conda create --name your_env_name
>> conda activate your_env_name

Next, I recommend the installation of those libraries:
1. geopandas
>> conda config --env --add channels conda-forge
>> conda config --env --set channel_priority strict
>> conda install python=3 geopandas

2. cartopy
>> conda install -c conda-forge cartopy

3. xarray ***
>> conda install -c conda-forge xarray dask netCDF4 bottleneck

4. rioxarray
>> conda install -c conda-forge rioxarray

5. matplotlib
>> conda install -c conda-forge matplotlib

About those libraries...

* _xarray_ is the MUST for NetCDF data analysis. It can easily transform data to dataset or data array, and then offer so many possibilities for operations on data.
* _Geopandas_ and _rioxarray_ are really great when comes the time to interact between NetCDF type data and GIS data like shapefiles or raster, or for adding spatial reference to NetCDF files.
* _cartopy_ and _matplotlib_ are essential for plotting data and data visualization. 

We are now ready for data analysis and visualization! 