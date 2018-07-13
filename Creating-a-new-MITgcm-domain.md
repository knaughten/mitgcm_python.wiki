This page describes how to create a new MITgcm domain and all its components:
* The grid (including interpolation of topography and ice shelf draft)
* Initial conditions (including ice shelf pressure load anomaly)
* Open boundary conditions
* Iceberg meltwater (optional)

The code creates polar spherical grids (i.e. regular in lat-lon space), with constant resolution scaled by cos of latitude. It is designed for realistic Antarctic domains including ice shelf cavities, which don’t do anything too weird with open boundary conditions. It has not been tested for domains with a periodic boundary (e.g. circumpolar domains).

The code itself should only take about 30 minutes to run in total. However, it might take you longer to make decisions about what you want, get a hold of datasets, etc.

Some instructions (eg file paths to datasets) are only relevant to BAS staff.