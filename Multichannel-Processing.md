Multichannel GPR systems require special handling taking into account the differences between channels. In addition, the amount of data can be very large, which again needs special handling.

There are scripts for reading and processing of Mala MIRA, ImpulseRadar Raptor and Sensors&Software Spidar multichannel data: [MalaProcessing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#malaprocessingm) (in folder *Mala_Import*), [ImpulseRadar_Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#impulseradar_processingm) (in folder *ImpulseRadar_Import*) and [Spidar_Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#spidar_processingm) (in folder *SensorsSoftware_Import*). 
After processing, you have two options:
1. Use a special binning script (Bin_MalaProc.m, Bin_ImpuseRadarProc.m and Bin_SpidarProc.m): Then you will have binned 3D data blocks from which you can e.g. create timeslices with [make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_timeslicesm). 
1. Use a script for creating Sampleslices with balanced channels ([Sampleslices_MalaProc.m.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#sampleslices_malaprocm) and [Sampleslices_ImpulseRadarProc.m.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#sampleslices_impulseradarprocm)): You will receive horizontal slices for each timestep in which the data for each channel and each profile will be normalized. This reduces stripe noise from different channel characteristics in the timeslices. You can use these sampleslices for the creation of timeslices ([make_Timeslices_from_SampleSlices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#make_timeslices_from_sampleslicesm)) or for the [Pondview.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#pondviewm).

For Mala data processing and binning are combined in [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm), but due to its long runtime for large data amounts, it is only recommended for smaller areas.

## MalaProcessing.m
This script reads the Mala MIRA raw data files and applies processing on the profiles. This corresponds to the first part of [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm) and is especially recommended for a large number of long profiles. The data is saved as single precision numbers. Each profile is saved individually. The next step afterwards is the binning using [Bin_MalaProc.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#bin_malaprocm).

## Bin_MalaProc.m
This script takes the processed profiles from [MalaProcessing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#malaprocessingm) and bins them onto a regular grid. This corresponds to the second part of [Mala3d.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm) and is recommended for a large number of long profiles. The data is saved as single precision numbers for reducing data volume.

## Sampleslices_MalaProc.m
This script uses the processed data from [MalaProcessing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#malaprocessingm) and creates channel-profile-balanced sampleslices. In oder to reduce the runtime, you can also decrease the number of samples.

## ImpulseRadar_Processing.m
This script reads the ImpulseRadar raw data files and applies processing on the profiles. The data is saved as single precision numbers. Each profile is saved individually. 

## Bin_ImpulseRadarProc.m
This script takes the processed profiles from [ImpulseRadar_Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#impulseradar_processingm) and bins them onto a regular grid. The data is saved as single precision numbers for reducing data volume.

## Sampleslices_ImpulseRadarProc.m
For ImpulseRadar data comparable to: [Sampleslices_MalaProc.m.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#sampleslices_malaprocm)

## make_Timeslices_from_SampleSlices.m
Use the sampleslices created from [Sampleslices_MalaProc.m.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#sampleslices_malaprocm), [Sampleslices_ImpulseRadarProc.m.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#sampleslices_impulseradarprocm) or [Pondview.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#pondviewm) to create timeslices.

## Spidar_Processing.m
This script reads the Mala MIRA raw data files and applies processing on the profiles. The data is saved as single precision numbers. Each profile is saved individually. 

## Bin_SpidarProc.m
This script takes the processed profiles from [Spidar_Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#spidar_processingm) and bins them onto a regular grid. The data is saved as single precision numbers for reducing data volume.

## Mala3D.m
Required files are *.rd3* (data file) with all channels in one file, *.rad* (header file) and *.pos* (positioning file) (=*rSlicer* folder) as well as a file for processing (e.g. *settings.txt*). The computer system has to be given at *platform* (1 Linux, 2 Mac, 3 Windows).
The steps applied in this script are described in the following part, but are also visualized in the flowchart below.

![Mala3d](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Mala3D.png)

_Flow chart of Mala3D. Setting specific variables equal to 1 will skip steps if the script has been run previously. This is useful for several runs with different settings (e.g. processing settings or bin grid sizes)._

First, if *userawdata=0* the header and positioning file are read for all profiles and the coordinates are corrected with the antenna offsets given in the header file. The profiles will be saved as *?.mat*- files (with ? being name of the data files + _ + number of the profile) in the folder *profiles2mat* containing all traces of the profiles and *?_info.mat* files which contain information on the traces (in rows: profile number, trace number of the channel, channel number, easting, northing, height, sampling interval, number of samples, trace number of this profile). Setting *userawdata=1* will save time in case the script has been run previously since then the raw data already converted into *.mat* is used.
The file *settings.txt* (Figure below) in the *rSlicer*-folder is read, in which the processing steps can be enabled/disabled and sorted. Additionally some processing steps require parameters. *settings.txt* can be produced by using [Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#process_singleprofilem) (for testing the best settings) first or by running [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm) (default settings). The program will generate *settings.txt*, if it is not able to find the file, break and request the user to modify the file and start again. Information on the available processing steps can be found in here. The steps listed in *settings.txt* will be applied to the 2D profiles before binning.

![Mala3d settings](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Settings.png)

_File ‘settings.txt’ in the rSlicer-folder. Numbers behind the names of the processing steps define the order of application (i.e. first: remove amplitude offset, second: constant trace distance,…). If this number is zero, the step will not be applied._

> Note: For the migration you can either give a number for the velocity (e.g. v-file[m/ns] 0.1) or you can give the name of a *mat-file*, which is situated in the same folder as the raw data. It needs to be a vector of velocities in m/ns with corresponding times in ns in a file which is given as *tv-file[m/ns]*. If you want to use more complicated velocity models, please export the profiles as *radargrams.mat* after basic processing and use [prepareMigrationFiles.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#preparemigrationfilesm) and [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm).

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
If you want to run the program again with a different number of profiles or settings be aware that *3D_Grid_R?*-folders and the *proc*-folder in *profiles2mat* will be overwritten! If you want to keep also the “old” data, you can rename the folders before running [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm) again.
If *rad=1* all profiles will be stored in *rSlicerfolder/profiles2mat/proc/radargrams.mat* additionally. This requires large memory and could be problematic for big datasets. For large datasets using [profiles2radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#profiles2radargramsm) is recommended for this purpose. Information on which profiles and channels are stored in there can be found in *radargrams.txt*. *x.mat* contains the x coordinates for the traces along a channel for each channel of each profile in a cell, *global_coords.mat* contains the corresponding global coordinates of the traces (if the area has been rotated, these are the rotated coordinates, which can be converted back to e.g. UTM by using *coordtrans.mat*), also in cells. *t.mat* is the time vector.
If *save_sgy=1*, the binned data in each rectangle is saved in sgy-format (32-bit integer, big endian) for visualization in Kingdom Suite  in the folder *sgy_3D_bins*. For importing the data into Kingdom, see tutorial [here](https://github.com/tinawunderlich/MultichannelGPR/wiki/Import-of-3D-blocks-into-Kingdom-Suite).