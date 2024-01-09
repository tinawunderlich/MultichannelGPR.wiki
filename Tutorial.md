For testing MultichannelGPR you can use the dataset provided in the folder *TutorialData*. It contains 7 parallel profiles measured with a GSSI SIR4000 and a 400 MHz antenna over some pipes. Coordinates are provided for the start and end points of each profile and during measurement markers have been set every 1 m along the profile. Some points of the area have been measured with GPS in order to georeference the resulting figures for visualization in a GIS.

### Step 1
Open MATLAB and the script *Convert_DZT.m*. Almost all scripts have a similar structure: In the first part you can change some parameters and after the line with *DO NOT CHANGE FROM HERE ON* the calculations are performed. 

For our data at hand we need to set the parameter `app='SIR4000'`. `dataplot=1` will display the read in data just to see if everything is ok. The following lines are for data collection with a GPS and for us the parameter `export2mat=1` needs to be set. This saves the data in the required *.mat* format for use with MultichannelGPR.

BILD 2

When you press RUN, a dialog box will appear in which you should select the folder with your data.

In the command window you can monitor the progress of the script.

BILD 3

When all profiles are read, they will be displayed in 7 figures. The black lines on top are the markers that were set every meter.

BILD 4

### Step 2

Open the script *Set_coordinates.m*. Set the `mode=1` and ignore the other parameters first. 

BILD 5

Press RUN and select the *mat-folder*, which was created in the first step. This folder contains your data in the required format for MultichannelGPR. 

BILD 6

Now, the script *Set_coordinates.m* reads your data, gets the markers, plots the figures again and exports a table with the profile coordinates and markers. It is named *Pipes_coordinates.txt* and is located in your *mat-folder*.

BILD 7

When you open this *txt*-file, you can see all your profiles, the coordinates of start end end points (all zero at the moment) and the number of markers in the last column. When you have a look at the protocol sheet you can see that all profiles were measured between x=0m and x=15m, thus they should all have 16 markers.

