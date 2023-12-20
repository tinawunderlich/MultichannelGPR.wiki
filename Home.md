# Welcome to the MultichannelGPR wiki!

![Logo](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Logo.png)
(December 2023)

# Introduction

MultichannelGPR is a collection of Matlab-Scripts for processing and visualization of Ground Penetrating Radar (GPR) data. Although it was originally intended for the use on Mala MIRA data, it evolved to a more general purpose program. You can also import GSSI and Pulse EKKO data. Once in the correct *.mat* format, the processing scripts can be applied independent of the original data format. The advantage of saving the data as *.mat* files is that it can also be read by Matlab or Octave without using the MultichannelGPR scripts and own processing or visualization can be applied. In addition, the binary format of *.mat* files is well documented
(https://www.mathworks.com/help/pdf_doc/matlab/matfile_format.pdf). Nevertheless, it is also possible to export the data in *.sgy* format for use in other programs.

Note: The scripts have not been tested with Octave!

# Getting started with MultichannelGPR

1. Clone the repository: `git clone git@github.com:tinawunderlich/MultichannelGPR.git` or download a zip-file.
1. You will now have a folder structure containing MATLAB scripts. The scripts are sorted in different folders and this folder structure has to be correct to ensure proper setting of paths in between the scripts.
1. When running a script and a message occurs saying "File xy.m is not found in the current folder or on the MATLAB path", please choose "Change folder".
1. For the general workflow for your specific data, have a look below. 
1. Please make sure that your paths and file names do not contain any spaces.

# System requirements

The scripts have only been tested with MATLAB, but some of them should also run under Octave. The runtime of the scripts is depending on several factors such as e.g. computer memory, number of channels and profiles, MATLAB version and length of profiles. Nevertheless, it is easily possible to run the program on a normal laptop (I used a Mac Book Pro with 2.7 GHz Intel Core i5, 8 GB RAM and MATLAB R2020b) for “standard” data sets. To improve runtime some parts of the processing have been parallelized using the Parallel Computing Toolbox, but this toolbox is optional (Figure below). This speeds up the computation significantly, especially on systems with several cores. Most of the scripts have also been tested with an older version of MATLAB (R2016a). If you experience problems, please also provide information about your MATLAB version and computer used.

![System requirements](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/SystemRequierements.png)

*Used MATLAB version and required toolboxes. Toolboxes with certain=0 are optional.*


# Data requirements and proposed standard workflows
You need GPR data from one of these equipments:

## Mala MIRA
**Mala MIRA data** used for this program is the one intended to be used for rSlicer (later named as “the rSlicer folder”). This data consists for every profile of
1. a *.rad* file (ascii) with the general settings such as number of samples, time range and offsets of the antennas to the positioning device (prisma for total station or GPS antenna),
2. a *.pos* file (ascii) with trace numbers and corresponding coordinates (of the positioning device), and
3. a *.rd3* file (binary) with the data of all traces and channels for this profile.

The main script of the program is called [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm), which loads these three data files for each profile, converts the raw data to *.mat* files, applies processing steps to the data and saves them as *.mat* files and then bins the data on a regular grid. If the area size is larger than handable by the computer, it can be divided into several rectangles.

The connections between the scripts (blue ellipsoids) with input and output data
(hexagons) is visualized in the figure below. A general workflow based on this sketch, which can be applied to “standard data sets” will be given below.

![Workflow](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Workflow.png)
_Architecture of MultichannelGPR (blue ellipsoids are scripts, hexagons are datasets)_

The proposed workflow for Mala MIRA data is following:

1. [Check_t0.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#Check_t0m) (find best settings for t0 correction, which is probably "channelshift")
1. [Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#Process_SignleProfilem) (find best order of processing steps and export this list of steps for use in [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm))
1. [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm) (use the settings determined in the previous step to process the data before binning)

Now you should have the binned 3D blocks of data and the processed radargrams. Depending on what your aim is and if you need additional processing steps applied on either the 3D-blocks or the radargrams you can use different scripts now. To have a first look at the data now, it is convenient to make timeslices using the script [make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_Timeslicesm) and plot the timeslices together with the radargrams using [Tsl_Radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#Tsl_Radargramsm). To have a look at the binned 3D block from all directions use [View_3Dblock.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#View_3Dblockm).

For further processing of the binned 3D blocks use [Processing_3Dblocks.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#Processing_3Dblocksm) and for generation of radargrams from the binned data (either along the binning grid or freely along straight lines) use can use [Bins2radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#Bins2radargramsm) or [make_Radargram.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_Radargramm).

Radargrams in a specific format (created by [Bins2radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#Bins2radargramsm), [make_Radargram.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_Radargramm), sometimes [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#Mala3Dm) or [profiles2radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#profiles2radargramsm)) can be postprocessed using [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#Processingm).

If you have divided the area into several rectangles you can join these together using [Joining_Areas.m](Scripts_for_3D/Joining_Areas). Nevertheless, this is not needed for the previously mentioned scripts such as [make_Timeslices.m](Scripts_for_3D/make_Timeslices), because they use the data of the smaller rectangles and join them internally.

The data is stored in a specific folder structure inside the rSlicer folder (Figure below).

Renaming of folders is possible, but might lead sometimes to errors and malfunctioning and should thus be used carefully.

![Ordnerstruktur](uploads/a88d5c826e5ad81034ee6c6f1f23b114/Ordnerstruktur.png)
*Folder structure contained in the rSlicer folder*
