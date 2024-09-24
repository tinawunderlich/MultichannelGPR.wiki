## Check_t0.m

This script is used to test different t0 corrections on the data (Malå MIRA, GSSI or data in *.mat*-format). Settings can be tested and results are directly shown on a graphical user interface (GUI, Figure below). No processed data will be saved!
Required files are 
1. for Mala: *.rd3* (data file) with all channels in one file, *.rad (header file) and *.pos (positioning file) (=rSlicer folder).
1. for GSSI: *.DZT* (data file).
1. for MultichannelGPR *.mat*-format: *radargrams.mat, t.mat, x.mat* and *global_coords.mat*.

A bandpass (100 – 600 MHz) and DC-removal are applied to the original data before opening the GUI, because these are the processing steps normally used before t0 correction.

Possible methods of t0-correction are:
* t0-pick on reference trace and cross-correlation: *Trace number, Channel* and *Profile* can be chosen and a value of *t0 [ns]* must be given in part a) of the GUI (see figure below). The red line shows where the trace will be cut. Now the cross-correlation of every trace and the reference trace will be calculated individually. The correlation with the best correspondence will be chosen to shift the trace and cut at t0.
* Amplitude threshold criterium: An amplitude threshold has to be given. If the box *normalize data* before t0 correction is ticked, the value has to be adjusted. The x-axis in part b) can be an indication to find the range in which the value has to be. The threshold is also shown as red line on the reference trace in part a) of the GUI, but the choice of reference trace has no influence on the correction.
* Channelshift for each profile: For each profile, the channelshift will be done individually. The first channel is seen as reference channel. An average trace of each channel will be calculated and shifted by maximum +/- 40 samples. For each shift the correlation coefficient with the mean trace of the first channel will be calculated. The shift with the best correlation will be saved. The resulting shift in samples for the profile chosen in part b) is displayed below the field where the correction method can be selected (red font).
* Channelshift for all profiles: The determined *shiftsamples* of a reference profile, which can be selected in part a) of the GUI, is used for all profiles.

![t0](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/CheckT0.png)

Each part of the GUI has been given a light blue letter for explanation purposes.
Some parts of the interface only unlock when they are required for the chosen method.

a.	This plot shows the first 10 ns of the reference trace, which is used for method 1. Some methods, for example the first or second, require selecting a channel, profile, trace number and/or the threshold value. They can be typed in here. These fields only unlock when needed.

b.	Here, the profile can be selected whose traces are shown in the plots in the right- hand side. You can step through the profiles for the given settings and have a look if the results are fine for all profiles.

c.	This wiggle plot shows the original data traces (first trace of each channel) of the profile selected in part b).

d.	The original data after applying DC-removal and a bandpass are shown in this plot. The number on the x-axis represents the channel number.

e.	The first data trace of each channel after applying the chosen t0 correction method are shown here. If normalize data before t0 correction is selected the wiggle will be normalized, what also can be seen at the range of the x-axis.

f.	This plot shows the complete profile (all channels) after applying the chosen t0 correction.

g.	Bottom row of this GUI (from left to right):
 
* save settings: When this button is clicked, a file named ‘data_t0check_Settings.txt’ is generated in which information on the currently used t0 correction method are saved.
* Choose threshold: The value of the threshold can be given here. It is displayed as red line in plot a).
* Choose tmax for plotting: the length of the y-axis of plot c)-f) can be changed here.
* Choose method for t0 correction: This is a drop-down menu with options for the correction method. Below this the parameter of the currently used method is written in red.
* Normalize data before t0 correction: If checked, data is normalized and therefore the range of the x-axis of plot d) will change. If the threshold method is selected, the value of the threshold needs to be adjusted. In processing the data this step (normalization) should then also be carried out before applying the t0 correction.

## Join_Radargrams.m
Sometimes you can have two different datasets in the required *.mat*-format, but want to merge them into one set of files. Then you can use this script. It lets you choose two folders with the required *.mat*-files and merges them. A new folder *mergedRadargrams* will be created in the first chosen folder containing the complete set of data files and a documentation.
> Attention: Until now it was only tested in time domain and with the same length of time vectors! Theoretically you can also merge data in depth domain and with different lengths of t.mat, but please use with caution.

## make_constant_dz.m
This is a script for making a new depth vector with constant *dz* and adjusting the radargrams: When you applied topomigration with given *zmin/zmax* but different velocity models for each profile, the radargrams will all have different *dz* and thus different lengths. With this script the depth vector and radargrams are interpolated onto a unique depth vector with constant *dz*.

## make_smooth_Topo.m
When taking the topography directly from GPS measurements, they are partly a bit noisy and may contain jumps. This is strongly affecting the topomigration in a negative way. So before topomigration, be sure that you smooth the topography. This script is not using each profile individually, but taking all profiles over the complete area, taking out the topography and smoothing it in 2D. Then, for each profile the smoothed topography is extracted and set back to *global_coords.mat*.

Sometimes for large data sets you might had to split your profiles into different parts (e.g. Mala MIRA data split up into 16 folders each for one channel). Then you can give the number of folders in the parameter *num_folders*. This lets you choose e.g. 16 folders during start-up. The data from all folders is combined. This ensures that there are no jumps between different channels. If you want to smooth just one dataset, set *num_folders=1*.


## prepareMigrationFiles.m
For the migrations in [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm) you need a velocity model (*vgrid.mat*) and a topography file (*topo.mat*) (for the topomigration only). You can either create them manually in the correct format or use this script.
For the velocity model you have different options:

1. A constant velocity for all profiles.

1. A constant velocity for each profile, but differently between profiles.

1. A 1D velocity model for all profiles, where you define a velocity for different times.

For the topography you can either use the topography already incorporated in *global_coords.mat*, or you can provide the topography along the profiles in a *.txt*-file. When you provide a *.txt*-file, the (smoothed) topography will also be saved in *global_coords.mat*.
There is also an option for smoothing the topography along the radargram, which is highly recommended!
The resulting files are *vgrid.mat* and *topo.mat*. 

The data format of the resulting files is: Both contain 1 x n cells (with n=number of radargrams). In *vgrid.mat* each cell contains a matrix of size ns x ntr (with ns=number of samples and ntr=number of traces) with the velocities for each sample/trace in m/ns. In *topo.mat* each cell contains a matrix of size ntr x 1 with the heights of each trace in m.

> Note: Sometimes the smoothing of topography just along each profile is not enough. If you encounter problems or jumps in topography between neighboring profiles, use [make_smooth_Topo.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D/_edit#make_smooth_topom) before creating *vgrid.mat* and *topo.mat*.

The script will also display the recommended zmin and zmax values for the topomigration, which you can set in settings.txt when using [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm). For this purpose it determines the maxtopo, mintopo and maxdepth for all profiles and creates "nice" (rounded) numbers for zmin and zmax.

![zmin and zmax](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/topo_minzMaxz.png)

The workflow for processing, preparation of migration files and migration for data in *radargrams.mat*-format is shown in the figure below.
> Note: Please take care that your data has a constant trace spacing if you want to perform a migration. You can use [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm) to make a constant trace spacing. This has to be done before preparing your *vgrid.mat* and *topo.mat* files!

![migration files](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/MigrationGSSI.png)

## Process_SingleProfile.m
This script is used to test all available processing steps in order to show immediate changes in the data. It is provided with a graphical user interface (GUI, see figure below). Saving the order and parameters of the applied processing steps into a file *setting.txt* is optional and can be used in [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm). No processed data will be saved.
Required files are 

1. for Mala: *.rd3* (data file) with all channels in one file, *.rad (header file) and *.pos (positioning file) (=*rSlicer* folder).
1. for MultichannelGPR *.mat*-format: *radargrams.mat, t.mat, x.mat* and *global_coords.mat*.

![Process single profile](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Process_SingleProfile.png)

Each part of the GUI has been given a light blue letter for explanation purposes.

a.	In this part the colour scale of the plot shown in part f) can be changed. *Auto* is the min-max colour scale. If *1%* is chosen, the minimum and maximum value of the colour scale is set to min(data)+1% and max(data)-1%. *3%* will work accordingly.

b.	After applying some processing steps, the processed data is shown in plot f). Displaying raw or processed data can be changed here for direct comparison.

c.	Which channel of which profile shown can be selected with these two menues. If *All* is chosen, all channels of the selected profile are shown in ascending order.

d.	Aspect ratio specifies the proportions of the axes of the plot.

e.	The processing step of any box ticked in part g) will be shown in this register in the order in which they got selected. It is possible to change the sequence by either unticking or ticking the boxes in a different order or by dragging steps to the position wanted. Apply applies the currently selected processing steps to the profile and its channel(s) which are shown in the plot. *Delete all* clears the register. *Save settings* generates a file *Settings.txt* which contains all selected processing steps and information in the same order. It can be directly used for [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm) or [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm).

f.	This plot shows the channel(s) of the profile selected in part c). If *All* is chosen for displayed channels the red lines divide the channels from each other. It depends on the selection made in part b) if raw or processed data is shown.

g.	The processing steps can be chosen in this part of the GUI. Parameters can be changed for some steps. The fields only activate if the step is ticked or a variation is possible (e.g. for some methods of t0 correction). For testing different t0 correction methods using [Check_t0.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#check_t0m) previously is a better and faster option. 
> For the migrations you can only use a constant velocity here. If you want to use special velocity functions, you can create these using [prepareMigrationFiles.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#preparemigrationfilesm) and use them during [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm).

The order in which the different steps are selected is the same as the application will apply by pressing Apply in part e). How to change the order of the processing steps is described in part e).

Descriptions of the individual processing steps can be found [here](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps).

## Processing.m
This script can be used to apply processing steps to radargrams stored in format *radargrams.mat*. These can have been created from Mala,  GSSI or other data before. You can give the number of single or several radargrams. Processing steps will be read from a *settings.txt*-file (Figure below), which is automatically created if not present. You can then edit this file and start the script again. The processed radargrams are stored in a folder *processed* in the same format as before.

![Processing](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/settingsRadargrams.png)

## profiles2radargrams.m
This script is used to store the data of processed profiles from [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm) or [MalaProcessing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#malaprocessingm) in one data file *radargrams.mat*. For small campaigns this also can be done by setting *rad=1* in [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm).
Required files are *?_info.mat* (with ? being the name of the data file + profile number) from the *rSlicerfolder/profiles2mat*-folder,	*profileinfo.mat* and *?.mat* from the *rSlicerfolder/profiles2mat/proc*-folder.
The computer system has to be given at *platform* (1 Linux, 2 Mac, 3 Windows). Name of the data files (*name*), number of profiles (*profiles*) and channels (*channels*) has to be given too.
The script will check if the memory required for creating *radargrams.mat* is larger than the memory available. In this case the script will stop and the number of selected profiles or channels has to be reduced. Otherwise the script will continue with writing the data of the profiles and channels in *radargrams.mat*. Information on which profiles and channels are stored in there can be found in *radargrams.txt*. *x.mat* contains the x-coordinates for the traces along a channel for each channel of each profile in a cell, *global_coords.mat* contains the corresponding global coordinates of the traces, also in cells. *t.mat* is the time vector. The files will be stored in *profiles2mat/proc*.

## radargrams2sgy.m
This script exports the radargrams in the *radargrams.mat* format to *.sgy*. These *.sgy*-files can be read into [Kingdom Suite](https://github.com/tinawunderlich/MultichannelGPR/wiki/Import-of-3D-blocks-into-Kingdom-Suite) or other programs.

## Sort_Radargrams.m
This script assumes parallel profiles over an area and sorts them from south to north (changing the order of radargrams in the file)
and running from west to east (changing the direction of each radargram). Radargrams need to be stored in *radargrams.mat* format.


