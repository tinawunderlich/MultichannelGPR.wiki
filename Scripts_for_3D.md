## Bins2radargrams.m

This script is used to create radargrams along bins from 3D binned data from *3D_Grid_R?* folders in one data file *radargrams.mat*. If *proc=1*, processed data from */3D_Grid_R?/processed*-folder is used.

Required files are *t.mat*, *x.mat*, *y.mat* and *data.mat* from *3D_Grid_R?* folders (with ? being the numbers of rectangles given at rectangles) or *processed* folders.

1. x, y and t files are read in. A grid of the whole area is produced.
1. Data is read in.
1. Profiles of each x-coordinate (along y, in north south direction) are created.
1. Profiles of each y-coordinate (along x, in west east direction) are created.

Created files are:
* *x.mat*: Local coordinates along the profiles are saved in cells.
* *globalcoords.mat*: Coordinates of the start and end of each profile are stored in cells. If the area has been rotated in [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm) the coordinates are local/rotated
coordinates.
* *radargrams.mat*: Data of the radargrams are stored in cells.
* *t.mat*: corresponding time vector [ns]

Files are saved in folder *Radargrams_bins*. If processed data has been used for creating radargrams the data is saved in folder *Radargrams_bins_proc*.

## extract_3Dblock.m
With this script you can extract a smaller block from the binned 3D area. It will be saved in the same format in a folder named *Small_3Dblock/3D_Grid_R1* for further compatibility with the other scripts such as [make_Radargram.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_radargramm), [make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_timeslicesm), [Processing_3Dblocks.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#processing_3dblocksm) of [View_3Dblock.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#view_3dblockm).

## interpolate_Timeslices.m
If you created timeslices/depthslices with [make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_timeslicesm) and set wrong interpolation parameters, you can re-interpolate the timeslices in the *Timeslices/interpolated*-folder using this script (without creating the timeslices again, which can be quite time consuming).

## Joining_Adjusting_Tsl.m
If data is measured on several days and the coupling between the measurements changed, e.g. due to rain, the timeslices can look heterogeneous. To adjust the timeslices, the data from the two days need to be processed individually by [make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_timeslicesm) first and stored in two folders (e.g. day1, day2). Then the script [Joining_Adjusting_Tsl.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#joining_adjusting_tslm) reads the timeslices from the two folders, subtracts a mean or median value from each timeslice and joins them together. The resulting complete timeslices are stored in a new folder in the same format as other timeslices and can be plotted with [plot_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#plot_timeslicesm).

## Joining_Areas.m
This script can be used to combine data of rectangles to one area. For big campaigns this could be limited by computer memory. Required are files in the *3D_Grid_R?* folders of the rectangles selected at *numbers*. If *proc=1* the processed data stored in *3D_Grid_R?/proc* will be used. Subtraction of a mean or median trace is optional.
The data sets will be combined and stored in the folder *CompleteArea*. *data.mat* contains the joined data, *mask.mat* whether a bin contains data, *xgrid.mat* and *ygrid.mat* the coordinates and *topo.mat* the elevation of the bins.
The script is not necessary before [make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_timeslicesm) or [Processing_3Dblocks.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#processing_3dblocksm), which include merging of the blocks itself.

## Joining_Bins.m
In some cases you might have split your multichannel data into several channels and binned them separately. Thus, you have the same binning rectangles containing different data. You can now use this script for merging the data in these bins. The data is not interpolated.

## make_Radargram.m
This script is used to extract radargrams from binned data from the *3D_Grid_R?* folders (with ? being the numbers of rectangles given at *rect_start* and *rect_end*). If *proc=1* processed data from *3D_Grid_R?/processed* folder is used.
Required files are those stored in *3D_Grid_R?* folders. At *dx* you have to give the correct bin spacing of the 3D blocks.

You have two possibilities for selecting radargrams:

* For the first possibility the user has to give some values to determine start (*tsl_start*) and end (*tsl_end*) of the timeslice on which the radargrams can be selected. The timeslice will be displayed. By clicking at two points a radargram will be extracted between these points with a trace spacing of *dxrad*.
* Instead of picking locations of radargrams manually, a *.txt* file can be given with a list of the start and end coordinates (coordinates in columns: xstart ystart xend yend) of the required profiles. The trace spacing of the resulting radargram has to be given at *dxrad*. 

## make_Timeslices.m
This script is used to create timeslices from binned data from *3D_Grid_R?*-folders (with ? being the numbers of rectangles given at *rectangles*). If *proc=1* processed data from *rSlicerfolder/3D_Grid_R?/processed* folder is used (created with [Processing_3Dblocks.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#processing_3dblocksm)).
Required files are those stored in the *3D_Grid_R?*-folders.
The user has to give some values to determine start (*t_start*) and end (*t_end*) of the time vector in which the data is transformed in timeslices and the thickness (*thick*) of each timeslice. Furthermore the spacing of the bins of the timeslices (should be <= *dx* of binning of data cube) (*dx_tsl [m]*) has to be given as well as *nn_radius [bins]* which closes gaps of the given width by interpolation.
Note: For very small areas or if *dx_tsl* is too big the timeslice will look like a mesh due to the plotting method (for increased speed). Nevertheless, the georeferenced images that are later saved are not affected and will look normal.
There are four options available for creating the timeslices:
* sum absolute amplitudes
* rms of absolute amplitudes
* amplitudes at certain times
* absolute amplitudes at certain times

The method of interpolation can also be chosen. If *gridding=1* the data will be linearly interpolated. If *gridding=2* inverse distance weighting will be used, specified by *radius* and *power*.
A new folder *Timeslices* is created (or *Timeslices_proc* if *proc=1*), containing *coordtrans.mat* (which contains the local coordinates (after rotation) in the first two columns and the original coordinates (e.g. UTM) in the last two columns), *mask.mat* (bins without data contain NaN), *t_startende.mat* (vector of starting and ending of the timeslices), *topo.mat* (contains the topography of the bins), *tsl.mat* (which contains the data of the timeslices in cells), *xgrid.mat*, *ygrid.mat* and *tslinfo.txt* (a file containing the settings for creation of timeslices for further reference). Furthermore a folder interpolated within the *Timeslices* folder (resp. *Timeslices_proc*) is created which contains the files of the interpolated data (*xgrid_interp.mat*, *ygrid_interp.mat*, *tsl_interp.mat*, *topo_interp.mat*, *mask_interp.mat*, *coordtrans.mat*, *t_startende.mat*, *tslinfo.txt*) and all the figures saved with the GUI (Figure below).

![GUI make_Timeslices](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/makeTsl.png)

Each part of the GUI (Figure above) has been given a light blue letter for explanation purposes.
a)	This plot shows the timeslices. Axes depend on the choice made at d). The time of the timeslice is written as title. The colour bar depends on the range of the data in the timeslice shown.
b)	With this slider the timeslice shown in part a) is selected.
c)	In this part the colour scale of the plot shown in part a) can be changed. Auto color scale is min-max colour scale. If *1%* is chosen, the minimum and maximum value of the colour scale is set to min(data)+1% and max(data)-1%. *2%* will work accordingly.
d)	Ticking this box will change the displayed coordinates from the local coordinate system to the world coordinate system.
e)	The topography of the area will be displayed when this box is ticked.
f)	Pressing the upper save button will only save the currently displayed timeslice as georeferenced Tsl_*_**.png and Tsl_*_**.pgw (with * being ‘local’ if d) is not selected, ‘global’ otherwise; ** being the time range e.g. 0-5ns) for GIS usage and as TslFigure_*_**.png with axes and title for quick display. Pressing the lower save button will save all timeslices as the three files described previously in the coordinate system selected in part d). This does not include topography. For saving the topography as figure the upper save button has to be used while the topography is shown in part a). You can also save the timeslices as figures without the GUI using [Save_Tsl_Figures.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#save_tsl_figuresm).

When creating timeslices you have several options, also depending on your data (see next figure). If you have non-migrated data in time domain, you can create timeslices in a horizontal way parallel to t=0 (in a) this is shown for t_start = 0 ns, t_end = 32 ns and thick = 2 ns). For topography corrected/migrated data you have two options: horizontal slices in certain depths or slices following the topography. The creation of horizontal slices is shown in b) for t_start = 0 m (this is the top of the radargram images), t_end = 3.2 m and thick = 0.2 m; the creation of slices following the topography in c) for t_start = 0 m (this is the ground surface), t_end = 1.5 m and thick = 0.5 m.

![Options for creation of timeslices](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/make_TslOptions.png)


## prepareRadargramList.m
For creating arbitrary positioned radargrams from a binned 3D block you can use [make_Radargram.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_radargramm) for which you need a list of starting/ending coordinates of your planned profiles. For easier creation of this file you can use your GIS and create a shape-file with line features. prepareRadargramList.m can then be used to create a correctly formatted file from this shape-file.

## Processing_3Dblocks.m
This script is used to process 3D binned data from [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm) or [Radargrams2bins.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#radargrams2binsm). The processed 3D blocks are stored in *3D_Grid_R?/proc* folders.
Required files are *t.mat, x.mat, y.mat, z.mat, mask.mat* and *data.mat* from *3D_Grid_R?* folders (with ? being the numbers of rectangles given at *rectangles*).
*settings_proc3D.txt* (or a similar name, figure below) in the *rSlicer*-folder is read, in which the processing steps can be enabled/disabled and sorted. Additionally, some processing steps require parameters. If *settings_proc3D.txt* is not found the program will generate it with default values, stop and request the user to modify the file and start again.
Available processing steps are [Isochrone migration in 3D](https://github.com/tinawunderlich/MultichannelGPR/wiki/Migration#isochrone-migration-in-3d), [semblanceSmoothing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#semblancesmoothingm), [idw3dblock.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#idw3dblockm), [idw3dblock_topo.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#idw3dblock_topom), [linearInterpolation_3Dcube.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#linearinterpolation_3dcubem), [envelope.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#envelopem) and [coherence.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#coherencem). 

![Processing 3d](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/setting_3d.png)

_File ‘settings_proc3D.txt’ in the rSlicer-folder. Numbers behind the names of the processing steps define the order of application. If this number is zero, the step will not be applied. This example file calculates the envelope of each trace first and then makes a linear interpolation of the binned cube with a radius of 1.2 m._

Note: Due to large data sets, the functions will take a long time to run. Other functions are also planned for future versions. Ideas are welcome!

New folders for the rectangles are created (*3D_Grid_R?/processed*, with ? being the rectangle number). It contains a figure showing the location of the rectangle, *z.mat, x.mat, y.mat, data.mat, mask.mat* and *t.mat*. If the area has been rotated, *coordtrans.mat* is also saved which contains the local coordinates (after rotation) in the first two columns and the original coordinates (e.g. UTM) in the last two columns. It also contains a copy of the applied *settings_proc3D.txt*.

## Radargrams2bins.m
This script uses data in *radargrams.mat*-format, e.g. GSSI data, and bins them onto a grid. The same functionalities are used as in [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm), e.g. rotation of the area for smaller files, division into rectangles, and so on.

## Timeslices_kk_pieslicefilter.m
Sometimes timeslices (or depthslices) contain stripe noise due to various factors: bumpy surface (ploughing traces) or differences in antennas that are not sufficiently corrected. An easy way to reduce this noise, if it is just in one direction, is to apply a wavenumber-wavenumber (kk) pieslicefilter with cosine taper ([Wilken et al. 2012](https://link.springer.com/article/10.1007/s00367-012-0293-z)). But sometimes there are different directions of stripe noise in different parts of the area. This means cutting different parts and applying different filters before concatenating the areas again. This can be done with this script.

* Step 1: Load your georeferenced timeslices with stripe noise into a GIS and create a shape file with the polygons for the different areas (see figure below, left side). If you have stripe noise in one direction only, you can omit this step and use the setting *all_area=1*.
* Step 2: Set *use_old_settings=0*, *apply_to_tslnum=1* and choose as *tslnum* the timeslices where the stripe noise can be best seen. Run the script and choose the folder with the interpolated timeslices.
* Step 3: When a figure with one part of the area opens, you are asked to pick a line in the direction of the stripe noise (see figure below). This has to be done for every part of the timeslices, but is saved for later use.
* Step 4: The program now calculates the kk-spectrum of each parts and cuts out a "pieslice" in the direction of the stripe noise (see figure below). The resulting spectrum is converted back to x-y-domain and concatenated with the other filteres parts.

For *apply_to_tslnum* the spectra and a comparison figure for *tslnum* are saved. If *apply_to_all_tsl=1*, it will eb appleid to all timeslices and the result is saved in the same MultichannelGPR-format in a new folder (the name can be given). For creating georeferenced figures from this, please use [Save_Tsl_Figures.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#save_tsl_figuresm).

![Pieslicefilter](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Pieslicefilter.png)