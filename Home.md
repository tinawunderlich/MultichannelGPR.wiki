![Logo](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Logo.png)


## Introduction

MultichannelGPR is a collection of Matlab-Scripts for processing and visualization of Ground Penetrating Radar (GPR) data. Although it was originally intended for the use on Mala MIRA data, it evolved to a more general purpose program. You can also import GSSI data, Sensors&Software Pulse EKKO data (not tested too well, still experimental), Impulse Radar Raptor data, Mala single channel, Proceq and Radarteam Cobra CDB data (not tested too well, still experimental). Once in the correct *.mat* format, the processing scripts can be applied independent of the original data format. The advantage of saving the data as *.mat* files is that it can also be read by Matlab or Octave without using the MultichannelGPR scripts and own processing or visualization can be applied. In addition, the binary format of *.mat* files is well documented
(https://www.mathworks.com/help/pdf_doc/matlab/matfile_format.pdf). Nevertheless, it is also possible to export the data in *.sgy* format for use in other programs.

### Statement of need
MultichannelGPR was designed to overcome the more or less "black-box" commercial software packages. Although these are mostly complete processing and visualization packages producing nice results, the exact data processing flow is partly obscured and the data can be extracted only at certain stages in specified data formats. Additionally, these programs mostly run only under Windows and/or licensed on single computers. Using closed proprietary software the inclusion of special processing steps by the user is not possible.

What MultichannelGPR **is**: 
* A collection of scripts for custom-fit GPR processing, depending on the needs of every user and data set.
* Open source and extendable processing tool for multi- and single-channel data.
* A flexible tool with control and access to the data at any stage.
* A tool for easy export possibilities for figures of radargrams, timeslices and 3D-blocks.
* A program with some GUIs for particular purposes.
* Open for new features and improvements.

What MultichannelGPR **is not**: 
* A finished program with one single GUI where you can click on buttons ("black box") doing an automatic processing of GPR data without user interaction.


> Note: The scripts have not been tested with Octave!

## Getting started with MultichannelGPR

1. Clone the repository: `git clone git@github.com:tinawunderlich/MultichannelGPR.git` or download a zip-file.
1. You will now have a folder structure containing MATLAB scripts. The scripts are sorted in different folders and this folder structure has to be correct to ensure proper setting of paths in between the scripts.
1. For getting started you can use the [Tutorial](https://github.com/tinawunderlich/MultichannelGPR/wiki/Tutorial) for a step-by-step workflow with a test dataset.
1. When running a script and a message occurs saying "File xy.m is not found in the current folder or on the MATLAB path", please choose "Change folder".
1. For the general workflow for your specific data, have a look below. 
1. Please make sure that your paths and file names do not contain any spaces.
1. If you encounter problems, this might be caused by a variety of things, including "new" data formats that I have never tested (this can even be caused by different software versions when collecting data, a different mode of collection or another GNSS/total station device). You can create a bug report or suggest new/improved features using issues.
1. If you get an error message stating that some function requires a special toolbox, please contact me. As is it hard for me to find out about these dependencies, an email is much appreciated! My aim is to use no special toolboxes except from the basic MATLAB license.

## System requirements

The scripts have only been tested with MATLAB, but some of them should also run under Octave. The runtime of the scripts is depending on several factors such as e.g. computer memory, number of channels and profiles, MATLAB version and length of profiles. Nevertheless, it is easily possible to run the program on a normal laptop (I used a Mac Book Pro with 2.7 GHz Intel Core i5, 8 GB RAM and MATLAB R2020b) for “standard” data sets. To improve runtime some parts of the processing have been parallelized using the Parallel Computing Toolbox, but this toolbox is optional. This speeds up the computation significantly, especially on systems with several cores. Most of the scripts have also been tested with an older version of MATLAB (R2016a). If you experience problems, please also provide information about your MATLAB version and computer used.

Required optional toolboxes:
- Parallel Computing Toolbox (optional)



## Architecture of MultichannelGPR

The connections between the scripts (ellipsoids) with input and output data is visualized in the figure below. A general workflow based on this sketch, which can be applied to “standard data sets” will be given in the sections below.

![Workflow](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Workflow_neuSeptember2025.png)
_Architecture of MultichannelGPR_


## Data requirements and proposed standard workflows
You need GPR data from one of these equipments:

### Mala MIRA
**Mala MIRA data** used for this program is the one intended to be used for rSlicer (later named as “the rSlicer folder”). This data consists for every profile of
1. a *.rad* file (ascii) with the general settings such as number of samples, time range and offsets of the antennas to the positioning device (prisma for total station or GPS antenna),
2. a *.pos* file (ascii) with trace numbers and corresponding coordinates (of the positioning device), and
3. a *.rd3* file (binary) with the data of all traces and channels for this profile.

### New workflow (March 2026) for Mala MIRA data:
1. If you collected your data triggered by an external GPS mouse giving a PPS signal (time mode), you have to combine the coordinates and data traces with the use of the PPS signal. For this aim run *Mala_Import/convert_PPS2pos.m* first. This creates new *.pos*-files with the correct assignment of trace numbers and coordinates.
2. Use _Mala_CheckCoordinates.mlapp_, which is a GUI for manually checking the coordinates. You can also delete or move coordinate points. This is important when you have jumps e.g. due to missing GNNS accuracy.
3. Use [Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#process_singleprofilem) (find best order of processing steps and export this list of steps for use in the next script).
4. Run [MalaProcessing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#malaprocessingm) for reading raw data, setting coordinates and process the data.
5. Run _Sampleslices_MalaProc.m_, which takes all processed profiles and creates sample slices, where each channel is balanced. This reduces stripes in the timeslice. Caution: This script is slow if you have large areas!
6. For creating timeslices, you can use _make_Timeslices_from_SampleSlices.m_.
7. You can also visualize the sampleslices as a PondView with [PondViewer.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#pondviewerm).

### Old workflow (still works, but the new one is better ;-)):
The main script of the program is called [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm), which loads these three data files for each profile, converts the raw data to *.mat* files, applies processing steps to the data and saves them as *.mat* files and then bins the data on a regular grid. If the area size is larger than handable by the computer, it can be divided into several rectangles.

For very long profiles and a large area it might be better to separate the profile processing and binning into two scripts (for saving data in between and resolving memory issues). So instead of [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm) you can also use (1) [MalaProcessing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#malaprocessingm) for processing of the profiles and (2) [Bin_MalaProc.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#bin_malaprocm) for binning of the processed profiles.

> Note: If you collected your data triggered by the survey wheel and with GNSS/total station attached (distance mode), you can continue with the workflow below. If you collected your data triggered by an external GPS mouse giving a PPS signal (time mode), you have to combine the coordinates and data traces with the use of the PPS signal. For this aim run *Mala_Import/convert_PPS2pos.m* first. This creates new *.pos*-files with the correct assignment of trace numbers and coordinates. Afterwards continue with the workflow below.

The proposed workflow for Mala MIRA data is following:

1. [Check_t0.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#check_t0m) (find best settings for t0 correction, which is probably "channelshift")
1. [Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#process_singleprofilem) (find best order of processing steps and export this list of steps for use in [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm))
1. [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm) (use the settings determined in the previous step to process the data before binning)

Now you should have the binned 3D blocks of data and the processed radargrams. Depending on what your aim is and if you need additional processing steps applied on either the 3D-blocks or the radargrams you can use different scripts now. To have a first look at the data now, it is convenient to make timeslices using the script [make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_timeslicesm) and plot the timeslices together with the radargrams using [Tsl_Radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#Tsl_Radargramsm). To have a look at the binned 3D block from all directions use [View_3Dblock.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#View_3Dblockm).

For further processing of the binned 3D blocks use [Processing_3Dblocks.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#Processing_3Dblocksm) and for generation of radargrams from the binned data (either along the binning grid or freely along straight lines) you can use [Bins2radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#Bins2radargramsm) or [make_Radargram.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_Radargramm).

Radargrams in a specific format (created by [Bins2radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#Bins2radargramsm), [make_Radargram.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_Radargramm), sometimes [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#Mala3Dm) or [profiles2radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#profiles2radargramsm)) can be postprocessed using [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#Processingm).

If you have divided the area into several rectangles you can join these together using [Joining_Areas.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#joining_areasm). Nevertheless, this is not needed for the previously mentioned scripts such as [make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_timeslicesm), because they use the data of the smaller rectangles and join them internally.

The data is stored in a specific folder structure inside the *rSlicer* folder (Figure below).

> Renaming of folders is possible, but might lead sometimes to errors and malfunctioning and should thus be used carefully. Folders that need to be named as they are: 3D_Grid_R*, profiles2mat, proc. 

![Ordnerstruktur](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Ordnerstruktur.png)

_Folder structure contained in the rSlicer folder_

### GSSI data
**GSSI data** collected with SIR20, SIR3000, SIR30 and SIR4000 and using a variety of antennas (e.g. also DF antenna) can be loaded into MATLAB with DZT_Convert.m. This results in the general *.mat*-format required for MultichannelGPR (see here). 
If coordinates were collected directly with a GPS or total station (files *.dzg and *.dzx), these files are also read and combined with the GPR data. 
If the coordinates have not been recorded directly with the equipment and hand markers have been used, you can assign coordinates using Set_Coordinates.m. First, if mode=1 the radargrams are read and a file *_coordinates.txt (with * being the name of dzt-files) is exported. You can then open the txt-file and check for the correct number of markers. In the example file in the figure below all profiles should have 39 markers, i.e. Profile 1 is ok, in profile 2 one marker is missing and in profile 3 one marker has to be deleted.

![Coordinates file](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/CoordinatesGSSI.png)

In a next step, you can change to mode=2 and give mode2_options=[2 1; 3 -1]. This means that 1 marker will be added in profile 2 and 1 marker has to be deleted in profile 3. You can also add/delete markers in the same profile (e.g. for misplaced markers). For each line in mode2_options the corresponding radargram will be displayed and you can interactively set/delete markers by clicking. The file *_coordinates.txt will be updated. Again, open this file and set the correct starting and ending coordinates of the profiles.
Then, change to mode=3, in which the file with the correct coordinates will be read. These coordinates are assigned to the markers. If dx~=0, a constant trace spacing of dx will be calculated and all traces before the first marker and after the last marker will be cut. The radargrams can be saved as *.mat or *.sgy-files.

After conversion and assigning of coordinates, all scripts can be used for further processing and visualization, except of Mala3D.m. For a general workflow, please have a look at the figure above.

### Mala Single channel data
You can import data measured with a **Mala single channel system** (with and without GNSS data) using the script MalaSingle_Convert.m. This has not been tested thoroughly, so please be careful. Any further help, suggestions and test data is appreciated.

### Sensors&Software - Pulse EKKO Noggin
You can import data measured with a **Pulse EKKO noggin system** and a survey wheel using the script Noggin_Convert.m. This has not been tested thoroughly, so please be careful. Any further help, suggestions and test data is appreciated.

### Sensors&Software - Spidar
You can import the multichannel data from a Spidar system equipped with a GNSS. The processing of the data is similar to the Mala data also taking into account time shift corrections between the different channels ([Spidar_Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#spidar_processingm) and [Bin_SpidarProc.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#bin_spidarprocm)). 

### ImpulseRadar - Raptor
You can import the multichannel data from a Raptor system equipped with a GNSS or total station. The processing of the data is similar to the Mala data also taking into account time shift corrections between the different channels ([ImpulseRadar_Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#impulseradar_processingm) and [Bin_ImpulseRadarProc.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#bin_impulseradarprocm)). 

### Proceq
You can import data measured with a **Proceq system** and a GNSS using the script Proceq_Convert.m. This has not been tested thoroughly, so please be careful. Any further help, suggestions and test data is appreciated.

### Radarteam Cobra CDB
You can import data measured with a **Cobra CDB system** and a GNSS using the script Radarteam_Convert.m. This has not been tested thoroughly, so please be careful. Any further help, suggestions and test data is appreciated.

### Other data
The *.mat*-format for radargrams in MultichannelGPR is as follows and you can bring any GPR data in this format in order to use the functionality of the program. The basic data consists of four files: *global_coords.mat, radargrams.mat, t.mat* and *x.mat*.
1. global_coords.mat contains 1 x n cells (with n=number of profiles*channels). In each cell you have a matrix of size ntr x 3 (with ntr=number of traces), which contains the coordinates of each trace (first column is Easting, second is Northing and third is the height).
1. radargrams.mat contains 1 x n cells (with n=number of profiles*channels). In each cell you have a matrix of size ns x ntr (with  ntr=number of traces and ns=number of samples),  which contains the amplitude values.
1. t.mat is a vector of size 1 x ns (with ns=number of samples) containing the time vector in nanoseconds.
1. x.mat contains 1 x n cells (with n=number of profiles*channels). In each cell you have a vector of size 1 x ntr (with ntr=number of traces), which contains the local coordinate along the profile, thus starting at 0 m and continuing until the length of the profile. 

## How to cite
If you use this program in your work, please cite it as:

Wunderlich, T., (2024). MultichannelGPR: A MATLAB tool for Ground Penetrating Radar data processing. Journal of Open Source Software, 9(102), 6767, https://doi.org/10.21105/joss.06767

[![Go to paper in "Journal of Open Source Software" (JOSS)](https://joss.theoj.org/papers/10.21105/joss.06767/status.svg)](https://doi.org/10.21105/joss.06767)

Older publication:
Wunderlich, T. (2021): MultichannelGPR – A New MATLAB-Tool for the Processing of GPR Data. ArcheoSciences, 45-1, 279-283. doi: https://doi.org/10.4000/archeosciences.10100