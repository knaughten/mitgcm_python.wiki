This page describes how to create a new MITgcm domain and all its components:
* The grid (including interpolation of topography and ice shelf draft)
* Initial conditions (including ice shelf pressure load anomaly)
* Open boundary conditions
* Iceberg meltwater (optional)

The code creates polar spherical grids (i.e. regular in lat-lon space), with constant resolution scaled by cos of latitude. It is designed for realistic Antarctic domains including ice shelf cavities, which don’t do anything too weird with open boundary conditions. It has not been tested for domains with a periodic boundary (e.g. circumpolar domains).

The code itself should only take about 30 minutes to run in total. However, it might take you longer to make decisions about what you want, get a hold of datasets, etc.

Some instructions (eg file paths to datasets) are only relevant to BAS staff. Some instructions also assume you are running MITgcm with the workflow used by most people at BAS (e.g. all files in `input/` are symlinked into `run/`).

# Install the code

To build the domain, you will need to clone the mitgcm_python repository and ideally be able to access it from any directory on your machine.

First, choose a directory to install the code in. I'll use `$HOME/python_code` as an example here. On the command line, `cd` into this directory.

To download the code,
```
git clone https://github.com/knaughten/mitgcm_python.git
```
This will make a directory called `mitgcm_python`. In order to access the code from any directory, add this line to the bottom of your `~/.bashrc`: 
```
export PYTHONPATH=$PYTHONPATH:$HOME/python_code
```
To make sure it worked, type `python` or even better `ipython`, and try this command:
```
import mitgcm_python
```
If there are no error messages, it imported successfully.

# Build the grid

For this section, you only need one module from the repository. Every time you launch ipython (or python) during this script, type this line:
```
from mitgcm_python.make_domain import *
```
## Generate lat-lon points
In ipython,
```
lon, lat = latlon_points(west_boundary, east_boundary, south_boundary, north_boundary, resolution, delY_filename)
```
For example, a grid from 85°W to 30°E, 84.2°S to 61°S, with 0.25° resolution:
```
lon, lat = latlon_points(-85, 30, -84.2, -61, 0.25, 'delY_WSB')
```
The script will print the values of `Nx`, `Ny`, and their factors. You want `Nx` and `Ny` to have some factors in the 15-30 range, as these tend to be the most efficient tile sizes. If `Nx` and/or `Ny` don't have these factors, tweak your boundaries and try again until you're happy. Here is a nice looking result:
```
Nx = 460 which has the factors [1, 2, 4, 5, 10, 20, 23, 46, 92, 115, 230, 460]
Ny = 374 which has the factors [1, 2, 11, 17, 22, 34, 187, 374]
```
Make a note of the values of `xgOrigin`, `ygOrigin`, and `dxSpacing`, which are also printed by the script, as you will need them later. Note that these variables come from the input arguments to `latlon_points`: `xgOrigin` is your western boundary mod 360 so it's in the range 0-360, `ygOrigin` is your southern boundary, and `dxSpacing` is your resolution.

## Interpolate BEDMAP2 topography

Without exiting ipython (so the variables `lon` and `lat` are still in memory),
```
interp_bedmap2(lon, lat, topo_dir, nc_outfile, bed_file=bed_file)
```
where
* `topo_dir`: path to directory containing the necessary BEDMAP2 binary files. Look at the function definition in `make_domain.py` to figure out what filenames you need; everything is on Scihub in the directory `/data/oceans_input/raw_input_data/bedmap2/bedmap2_bin/`. If your domain goes north of 60°S, you will also need the GEBCO bathymetry file in this directory (`/data/oceans_input/raw_input_data/GEBCO/GEBCO_2014_2D.nc` on Scihub).
* `nc_outfile`: filename for a NetCDF file that the script will create and save the temporary fields in.
* `bed_file`: optional keyword argument. If you have an alternate BEDMAP2 bathymetry file (say with some updates by Sebastian Rosier in the Filchner), put this file in the `topo_dir` and set `bed_file` to its filename. Otherwise, leave it out and the code will use the original BEDMAP2 file.
For example,
```
interp_bedmap2(lon, lat, '../topo_data', 'WSB.nc', bed_file='bedmap2_bed_seb.flt')
```

## Edit land mask

You might want to edit the land mask of your new domain. For example, Weddell Sea domains will typically fill everything west of the Antarctic Peninsula with land, and possibly extend the peninsula northwards, so the western boundary of the domain is closed. It can also be helpful to block out little islands and single-cell channels near the peninsula. 

If you need to do something like this, take a look at the function `edit_mask` in `make_domain.py`. Create a new value for `key` (an identifier string for your domain, such as `'WSB'`) and code up a new case for the middle section of the function. It will help to look at the NetCDF file output by `interp_bedmap2` in something like ferret or ncview, and figure out exactly which sections you need to fill with land. 

There are a few utility functions you can use, all stored in utils.py: 
* `mask_box`: fill a box, defined by lat and lon boundaries, with land
* `mask_iceshelf_box`: only fill ice shelf points in the given box with land
* `mask_above_line`: fill everything north of a line segment, defined by two points, with land
* `mask_below_line`: fill everything south with land

When you're ready, run the script in ipython:
```
edit_mask(nc_infile, nc_outfile, key=key)
```
For example,
```
edit_mask('WSB.nc', 'WSB_edited.nc', key='WSB')
```

## Choose vertical layer thicknesses

When you ran `interp_bedmap2`, it will have printed the deepest bathymetry in your domain. If you ran `edit_mask`, it will have also printed this value, in case it changed. Make sure that the sum of your vertical layer thicknesses is slightly greater than this value. Put them in a plain text file, one value per line (positive, in metres), with no commas.

## Digging and zapping

Now we need to address two problems which can arise from ice shelves and z-levels. First, it is sometimes necessary to dig (artificially deepen) the bathymetry in regions with very thin water columns, so that all ocean cells are properly connected in accordance with the BEDMAP2 mask, and the grounding line locations are preserved. Otherwise, subglacial lakes can form with sections of the domain being artificially disconnected. Second, very thin ice shelf drafts should be removed, otherwise this triggers a nasty masking bug in MITgcm (as of July 2018 it is about to be fixed in the master code). To complete both of these steps, run:
```
remove_grid_problems(nc_infile, nc_outfile, dz_file, hFacMin=hFacMin, hFacMinDr=hFacMinDr)
```
where 
* `nc_infile`: NetCDF grid file after you edited the mask
* `dz_file`: plain text file with your vertical layer thicknesses
* `hFacMin` and `hFacMinDr`: agree with the values in your `input/data` namelist to MITgcm
For example,
```
remove_grid_problems('WSB_edited.nc', 'WSB_final.nc', 'dz_vals', hFacMin=0.1, hFacMinDr=20.)
```

## Write to binary
Now it's time to put the bathymetry and ice shelf draft fields in the binary format for reading into MITgcm:
```
write_topo_files(nc_file, bathy_file, draft_file)
```
For example,
```
write_topo_files('WSB_final.nc', 'bathy_WSB', 'draft_WSB')
```

## Edit MITgcm configuration files
### `input/data`
Section `&PARM01`: 
* Make sure that `readBinaryPrec=64`, because the three binary files we just wrote are 64-bit not 32-bit.
* If you're also using xmitgcm to convert your binary output to NetCDF, temporarily change `debugLevel` to 1 or higher so you can generate a new `available_diagnostics.log` reflecting the new number of vertical layers.
Section `&PARM04`: 
* Update `xgOrigin`, `ygOrigin`, and `dxSpacing` based on the values printed by latlon_points.
* Set delYfile to the file output by latlon_points (eg 'delY_WSB'). 
* delR should be a list of your vertical layer thicknesses. 
Section `&PARM05`: 
* Set `bathyFile` to the bathymetry file output by `write_topo_files` (eg `'bathy_WSB'`). 
You'll probably have to update the number of vertical layers in a few variables which have the form <number of layers>*constant - for my configuration I needed to change `tRef` and `sRef` (both in section `&PARM01`), but your configuration might have other such variables, or maybe even none. 

### `input/data.shelfice`
Set `SHELFICEtopoFile` to the ice shelf draft file output by `write_topo_files` (eg `'draft_WSB'`).
Set `SHELFICEloadAnomalyFile` to some temporary filename (eg `'pload_tmp'`) - more on this later.

### `input/data.pkg`
Set `useMNC=.true`. This is just temporary so we can create a NetCDF grid file.

### `input/data.obcs`
In section `&OBCS_PARM01`, update the values of `OB_Iwest`, `OB_Ieast`, `OB_Jsouth`, and `OB_Jnorth` as needed to reflect the new values of `Ny` (for `OB_Iwest` and `OB_Ieast`) and `Nx` (for `OB_Jsouth` and `OB_Jnorth`). They will each be in the  form <Nx or Ny>*<constant such as 1 or -1>.

### `code/SIZE.h`
Update the values of `Nz` (number of vertical layers), `sNx`, `sNy` (tile dimensions) and `nPx`, `nPy` (number of tiles in each dimension) such that `sNx`*`nPx`=`Nx`, `sNy`*`nPy`=`Ny`, and `sNx`, `sNy` are both around 15-30. Later, you can do proper benchmarking to figure out what is the optimum tile size, but it will likely be around this range. 

Your total number of processors is `nPx`*`nPy`; make sure your `aprun` commands and PBS job scripts reflect this. 

### `code/packages.conf`
Add the line `mnc` to this file if it's not already there.

Copy the files pointed to by `delYfile`, `bathyFile`, `SHELFICEtopoFile`, and `SHELFICEmassFile` into the `input/` directory. Within this directory, make a copy of `SHELFICEtopoFile` to the temporary filename pointed to by `SHELFICEloadAnomalyFile.`

Finally, recompile the model to apply the changes in `SIZE.h`.

## Make NetCDF grid files

Run the model just long enough to output NetCDF grid files, one per processor. Note that before these grid files are written, each package within MITgcm does some consistency checks. We need to fool the model to get past this stage. This is the purpose of the temporary `SHELFICEloadAnomalyFile`, just so MITgcm doesn't die because no such file exists or has the wrong dimensions. You might also have to switch some packages off depending on your configuration and MITgcm version. T

he model will die at some point during initialisation, probably when it can't find the initial conditions. But if you've fooled it enough, it will have written a bunch of files of the form `grid.t*.nc` in the `run/` directory. Make sure they are all the same size (with `ls -l`); it's possible a couple of processors didn't have time to finish writing their grid files before one processor got to the initial conditions stage and died. If you're unlucky enough for this to happen, just run it again and hopefully you won't be unlucky twice.

## Glue the grid files together

This will create one global NetCDF file. You can do this on Archer (use the interactive serial postprocessing nodes) but I found it was faster to copy all the files onto my local desktop and do the processing there.

### Make sure you have NCO

If `which ncrcat` on the command line doesn't come up with anything, either install NCO (on your local machine) or try `module load nco` (on Archer or Scihub; you might have to unload some other modules first).

### Link glueing scripts
On the command line (not ipython),
```
ln -s $ROOTDIR/utils/scripts/gluemnc
ln -s $ROOTDIR/utils/scripts/xplodemnc
```
where `$ROOTDIR` is the path to your copy of the MITgcm source code. 

### Edit `gluemnc`
Depending on your version of NCO, you might need to edit `gluemnc` (in which case `cp` the file rather than `ln -s` in the previous step). I was getting errors saying `unrecognized option --dbg_lvl=0` which ultimately led to a global grid file with only the vertical variables in it, and no lat-lon fields at all. To fix this, near the top of `gluemnc` I set the variable `DEBUG` to an empty string instead of its original value of `--dbg_lvl=0`. Might be best to do the same, just to be safe.

### Run the glueing script
On the command line,
```
./gluemnc grid.t*.nc 
```
and then go get a cup of tea because this can take a while. If it worked, it should produce the file `grid.glob.nc` which includes variables such as `hFacC`, `Ro_surf`, `Depth`, etc. This file can now be used by the `Grid` class in this repository, which is very useful for things like interpolation and plotting.

## Check the digging

Make sure the digging worked, according to the partial cells generated by MITgcm. In ipython,
```
check_final_grid('grid.glob.nc')
```
Assuming everything worked, you're done making the grid! Now undo any weird changes you made to the model:
* Delete the temporary `SHELFICEloadAnomalyFile` (to make sure you don't accidentally use it later!)
* Switch MNC back off in `input/data.pkg`.
* If you're using xmitgcm, copy `available_diagnostics.log` from `run/` into `input/`, and in `input/data` put `debugLevel` back to its original value.

