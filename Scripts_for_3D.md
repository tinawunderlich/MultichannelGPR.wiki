## Bin_MalaProc.m
This script takes the processed profiles from [MalaProcessing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#malaprocessingm) and bins them onto a regular grid. This corresponds to the second part of [Mala3d.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm) and is recommended for a large number of long profiles. The data is saved as single precision numbers for reducing data volume.

## Bins2radargrams.m

This script is used to create radargrams along bins from 3D binned data from *3D_Grid_R?* folders in one data file *radargrams.mat*. If *proc=1*, processed data from */3D_Grid_R?/processed*-folder is used.

Required files are *t.mat*, *x.mat*, *y.mat* and *data.mat* from *3D_Grid_R?* folders (with ? being the numbers of rectangles given at rectangles) or *processed* folders.

1. x, y and t files are read in. A grid of the whole area is produced.
1. Data is read in.
1. Profiles of each x-coordinate (along y, in north south direction) are created.
1. Profiles of each y-coordinate (along x, in west east direction) are created.

Created files are:
* *x.mat*: Local coordinates along the profiles are saved in cells.
* *globalcoords.mat*: Coordinates of the start and end of each profile are stored in cells. If the area has been rotated in [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm) the coordinates are local/rotated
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

## Mala3D.m
Required files are *.rd3* (data file) with all channels in one file, *.rad* (header file) and *.pos* (positioning file) (=*rSlicer* folder) as well as a file for processing (e.g. *settings.txt*). The computer system has to be given at *platform* (1 Linux, 2 Mac, 3 Windows).
The steps applied in this script are described in the following part, but are also visualized in the flowchart below.

![Mala3d](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Mala3D.png)

_Flow chart of Mala3D. Setting specific variables equal to 1 will skip steps if the script has been run previously. This is useful for several runs with different settings (e.g. processing settings or bin grid sizes)._

First, if *userawdata=0* the header and positioning file are read for all profiles and the coordinates are corrected with the antenna offsets given in the header file. The profiles will be saved as *?.mat*- files (with ? being name of the data files + _ + number of the profile) in the folder *profiles2mat* containing all traces of the profiles and *?_info.mat* files which contain information on the traces (in rows: profile number, trace number of the channel, channel number, easting, northing, height, sampling interval, number of samples, trace number of this profile). Setting *userawdata=1* will save time in case the script has been run previously since then the raw data already converted into *.mat* is used.
The file *settings.txt* (Figure below) in the *rSlicer*-folder is read, in which the processing steps can be enabled/disabled and sorted. Additionally some processing steps require parameters. *settings.txt* can be produced by using [Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#process_singleprofilem) (for testing the best settings) first or by running [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm) (default settings). The program will generate *settings.txt*, if it is not able to find the file, break and request the user to modify the file and start again. Information on the available processing steps can be found in here. The steps listed in *settings.txt* will be applied to the 2D profiles before binning.

![Mala3d settings](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Settings.png)

_File ‘settings.txt’ in the rSlicer-folder. Numbers behind the names of the processing steps define the order of application (i.e. first: remove amplitude offset, second: constant trace distance,…). If this number is zero, the step will not be applied._

Processed profiles will be saved in the folder *proc* found in *profiles2mat*. Profile number, sampling interval, number of samples, number of channels and number of traces per channel are stored in columns in *profileinfo.mat*. The coordinates and further information is stored in *profiles2mat/?_info_proc.txt*. The folder will also contain a figure of the effects of the applied processing steps on the traces.
If *rotate_area=1*, the area is automatically rotated by an angle between -45° and 45° to obtain the minimum matrix size of the area. The complete area is displayed (Figure below). If *nofig=1*, no figures will be shown (this option is useful for remote use on a server without grafical user interface). Some information about the configuration is saved in *configuration.txt*. This file is later updated with information on the number of chosen rectangles and the overlapping border, the number of rectangles with data, bin size, the rotation of the area and the shift of the coordinate system.

![Mala3d area](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Flaechenplot.png)

_Display of whole area in local coordinates after rotation_

Based on the best rotation angle the memory size required for a rectangle with varying border (parameter *border* in the script) is calculated for the complete area and compared with the available computer memory. If the required memory is larger than 2/3 of the computer memory, the area has to be divided into smaller rectangles. The number of rectangles in x and y direction has to be given by the user in the command line. The script will stop if the area has not been divided into enough rectangles. The figure below shows the area with all rectangles lined in.

![Mala3d area2](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Flaechenplot_Aufteilung.png)

After dividing the measurement area into rectangles the processed data files are opened and only the traces in the current rectangle are read.
The traces for the current rectangle are binned onto a regular grid with a grid interval of *dx*. If there are several traces falling in one bin, the mean is calculated. If the program has been stopped before binning or a different bin size should be applied *useprocdata=1* will skip the processing part and use the processed profiles stored in *rSlicerfolder/profiles2mat/proc* for binning.
A new folder for the current rectangle is created (*3D_Grid_R?*, with ? being the rectangle number). It contains a figure showing the location of the rectangle (*Rectangle_Location.png*), *z.mat* which contains the elevation of the bin and the data with x and y coordinates (in m) and time vector (in ns) as *.mat*-files. *data.mat* is a 3D-matrix with time samples in the third dimension. Bins without data contain NaN. If a bin contains data or not is also saved in *mask.mat*. *x.mat* and *y.mat* have the same size as *data(:,:,1)* and *t.mat* has the same size as *data(1,1,:)*. If the area has been rotated, *coordtrans.mat* is also saved which contains the local coordinates (after rotation) in the first two columns and the original coordinates (e.g. UTM) in the last two columns. The folder also contains a copy of the applied *settings.txt*.

If the running program has been stopped, it can be started again to continue with the next rectangle by setting parameter *continuedata=1* and give the next rectangle number with *continuerectangle=?*. The number of rectangles, bin size and border are read from the file *configuration.txt*.
If you want to run the program again with a different number of profiles or settings be aware that *3D_Grid_R?*-folders and the *proc*-folder in *profiles2mat* will be overwritten! If you want to keep also the “old” data, you can rename the folders before running [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm) again.
If *rad=1* all profiles will be stored in *rSlicerfolder/profiles2mat/proc/radargrams.mat* additionally. This requires large memory and could be problematic for big datasets. For large datasets using [profiles2radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#profiles2radargramsm) is recommended for this purpose. Information on which profiles and channels are stored in there can be found in *radargrams.txt*. *x.mat* contains the x coordinates for the traces along a channel for each channel of each profile in a cell, *global_coords.mat* contains the corresponding global coordinates of the traces (if the area has been rotated, these are the rotated coordinates, which can be converted back to e.g. UTM by using *coordtrans.mat*), also in cells. *t.mat* is the time vector.
If *save_sgy=1*, the binned data in each rectangle is saved in sgy-format (32-bit integer, big endian) for visualization in Kingdom Suite  in the folder *sgy_3D_bins*. For importing the data into Kingdom, see tutorial [here](https://github.com/tinawunderlich/MultichannelGPR/wiki/Import-of-3D-blocks-into-Kingdom-Suite).

## prepareRadargramList.m
For creating arbitrary positioned radargrams from a binned 3D block you can use [make_Radargram.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_radargramm) for which you need a list of starting/ending coordinates of your planned profiles. For easier creation of this file you can use your GIS and create a shape-file with line features. prepareRadargramList.m can then be used to create a correctly formatted file from this shape-file.

## Processing_3Dblocks.m
This script is used to process 3D binned data from [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm) or [Radargrams2bins.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#radargrams2binsm). The processed 3D blocks are stored in *3D_Grid_R?/proc* folders.
Required files are *t.mat, x.mat, y.mat, z.mat, mask.mat* and *data.mat* from *3D_Grid_R?* folders (with ? being the numbers of rectangles given at *rectangles*).
*settings_proc3D.txt* (or a similar name, figure below) in the *rSlicer*-folder is read, in which the processing steps can be enabled/disabled and sorted. Additionally, some processing steps require parameters. If *settings_proc3D.txt* is not found the program will generate it with default values, stop and request the user to modify the file and start again.
Available processing steps are [Isochrone migration in 3D](https://github.com/tinawunderlich/MultichannelGPR/wiki/Migration#isochrone-migration-in-3d), [semblanceSmoothing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#semblancesmoothingm), [idw3dblock.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#idw3dblockm), [idw3dblock_topo.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#idw3dblock_topom), [linearInterpolation_3Dcube.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#linearinterpolation_3dcubem), [envelope.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#envelopem) and [coherence.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#coherencem). 

![Processing 3d](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/setting_3d.png)

_File ‘settings_proc3D.txt’ in the rSlicer-folder. Numbers behind the names of the processing steps define the order of application. If this number is zero, the step will not be applied. This example file calculates the envelope of each trace first and then makes a linear interpolation of the binned cube with a radius of 1.2 m._

Note: Due to large data sets, the functions will take a long time to run. Other functions are also planned for future versions. Ideas are welcome!

New folders for the rectangles are created (*3D_Grid_R?/processed*, with ? being the rectangle number). It contains a figure showing the location of the rectangle, *z.mat, x.mat, y.mat, data.mat, mask.mat* and *t.mat*. If the area has been rotated, *coordtrans.mat* is also saved which contains the local coordinates (after rotation) in the first two columns and the original coordinates (e.g. UTM) in the last two columns. It also contains a copy of the applied *settings_proc3D.txt*.

## Radargrams2bins.m
This script uses data in *radargrams.mat*-format, e.g. GSSI data, and bins them onto a grid. The same functionalities are used as in [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm), e.g. rotation of the area for smaller files, division into rectangles, and so on.

