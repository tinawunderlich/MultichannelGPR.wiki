> Important note: If you encounter problems with uigetdir or uigetfile when starting a script, please have a look at the [troobleshooting page](https://github.com/tinawunderlich/MultichannelGPR/wiki/Troubleshooting)


***

For testing MultichannelGPR you can use the dataset provided in the folder *TutorialData*. It contains 7 parallel profiles measured with a GSSI SIR4000 and a 400 MHz antenna over some pipes. Coordinates are provided for the start and end points of each profile and during measurement markers have been set every 1 m along the profile. Some points of the area have been measured with GPS in order to georeference the resulting figures for visualization in a GIS.

![1](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/1_Data.png)

## Importing the data and setting coordinates

### Step 1
Open MATLAB and the script *GSSI_Import/DZT_Convert.m*. Almost all scripts have a similar structure: In the first part you can change some parameters and after the line with *DO NOT CHANGE FROM HERE ON* the calculations are performed. 

For our data at hand we need to set the parameter `app='SIR4000'`. `dataplot=1` will display the read in data just to see if everything is ok. Especially check if offsetGPS_x/y and h_GPS (not in the screenshot) are set to zero. The following lines are for data collection with a GPS and for us the parameter `export2mat=1` needs to be set. This saves the data in the required *.mat* format for use with MultichannelGPR.

![2](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/2_DZT_Convert.png)

When you press RUN, a dialog box will appear in which you should select the folder with your data.

In the command window you can monitor the progress of the script.

![3](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/3_CommandWindow.png)

When all profiles are read, they will be displayed in 7 figures. The black lines on top are the markers that were set every meter.

![4](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/4_Rawdata.png)

### Step 2

Open the script *GSSI_Import/Set_coordinates.m*. Set the `mode=1` and ignore the other parameters first. 

![5](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/5_setcoords1.png)

Press RUN and select the *mat-folder*, which was created in the first step. This folder contains your data in the required format for MultichannelGPR. 

![6](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/6_selectfolder.png)

Now, the script *GSSI_Import/Set_coordinates.m* reads your data, gets the markers, plots the figures again and exports a table with the profile coordinates and markers. It is named *Pipes_coordinates.txt* and is located in your *mat-folder*.

When you open this *txt*-file, you can see all your profiles, the coordinates of start end end points (all zero at the moment) and the number of markers in the last column. When you have a look at the protocol sheet you can see that all profiles were measured between x=0m and x=15m, thus they should all have 16 markers. But in the *txt*-file, profile number 4 has only 15 markers. One marker was not set during the measurement. Close the *txt*-file.

![7](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/7_coords1.png)

### Step 3

Now in the script *GSSI_Import/Set_coordinates.m* set `mode=2` and `mode2_options=[4 1]`. This will read in profile 4 and you can add one marker by clicking with the mouse.

![8](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/8_setcoords2.png)

![9](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/9_setmarker.png)

### Step 4

Now open the file *Pipes_coordinates.txt* again. The number of markers is now 16 for all profiles. Using the protocol sheet you can now edit the coordinates of each profile. It does not matter how many digits your numbers have.

![10](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/10_coords2.png)

In the script *GSSI_Import/Set_coordinates.m* now change to `mode=3` and run it. The coordinates from the *txt*-file will be applied to the data. The option` dx=0.02` creates a constant trace distance of 2 cm during setting of coordinates. You now have a new folder inside the *mat*-folder which is named *setCoords* containing your data with coordinates. 

![11](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/11_setcoords3.png)

For checking, you can also open the variable *global_coords* in MATLAB, which contains 7 cells with the coordinates of your 7 profiles. For example *global_coords{2}* contains the x and y coordinates for each trace of profile 2 with 2 cm trace distance.

![12](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/12_globalcoords.png)

## Processing

### Step 5

Open the script [Scripts_for_2D/Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#process_singleprofilem) and run it. A dialog box will appear and you have to select the *setCoords*-folder. After the data is read, a GUI will appear (For Windows users: If the figure is too large for your monitor, you can double-click on the figure title to adjust it to your screen size).

![13](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/13_ProcessSinlge.png)

You can adjust the size of the radargram with *Aspect ratio=1/15* and you can also have a look at the other profiles by selecting another profile in the box. To increase the visibility, you can set the color scale to 3%, which sets the highest 3% of the amplitude values to black and the lowest 3% of the amplitude values to white.

Then you can select one or several processing steps by activating the boxes. They will be saved in the *Processing steps*-box in the same order as you activated them. Some steps require additional parameters that you can change after activation.

When you press *Apply* the processing steps will be applied from top to bottom in the list and the result is shown. You can now optimize the processing by changing parameters, adding or deleting functions or changing the order by drag-and-drop in the list. To see the effect of your changes, again press *Apply*.

![14](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/14_ProcessSingle2.png)

When you are happy with the result, you can save the settings by pressing *Save settings*. This will create a *txt*-file named *settings.txt* in the *setCoords*-folder. Close the GUI. 

> Note: No processed data will be saved with this script! This is just for finding the best processing steps and parameters.

You can now open the file *settings.txt* in a text editor. Each line starting with *do_...* represents one processing step and the number (>0) at the end of the line gives the order in which the processing steps are applied. If this number is 0, this step is not used. The lines directly after the *do_...*-lines are the parameters associated with the processing steps. You can also edit the settings in this file manually, before continuing to the next step.

![15](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/15_settings.png)

### Step 6

Open the script [Scripts_for_2D/Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm). This is now using the file *settings.txt* for processing of your data. The parameter `numbers=[]` tells the script to use all profiles (if you want to check if everything is ok and do the processing for a single profile only, you can also give the profile number here, e.g. `numbers=5` or a range of profiles, e.g. `numbers=2:6`). If you have not used the script [Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#process_singleprofilem) before (and thus do not have the *settings.txt*-file), this script will create a default *settings.txt*. Then run the script and give the *setCoords*-folder when asked for data.

![16](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/16_Processing.png)

When you activated the `plotflag=1`, figures will appear showing you the raw data on top and the processed data in the bottom. The processed data is saved in the folder *processed*.

![17](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/17_proc.png)

### Step 7

Until now you only have local coordinates. When you also measured some points in your local coordinate system with a GPS (see Protocol), you can now apply a coordinate transformation. For this you need to create a *txt*-file named e.g. *coordtrans.txt* (and saved in the *processed* folder). The first two column contain the local coordinates of (at least) two points and the last two columns the UTM coordinates.

![18](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/18_coordtrans.png)

### Step 8

Now run the script [Scripts_for_2D/Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm) again, but select the *processed*-folder. This does not contain any *settings.txt*-file and thus will create a default one. Open this file with a text editor. Deactivate all processing steps, but activate *do_helmertTransformation* as step 1 and give the correct name of the *coordtrans.txt*-file.

![19](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/19_settignscoordtrans.png)

Now run [Scripts_for_2D/Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm) again. It will apply a coordinate transformation to your data. You can also check the result when you have a look at the variable *global_coords* again.

## Creating timeslices

### Step 9

Now open the script [Scripts_for_3D/Radargrams2bins.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#radargrams2binsm). It will take the processed radargrams and bin them onto a regular raster. You can specify the grid cell size with `dx=0.1`. For saving memory the area can be rotated so that less cells are needed (`rotate_area=1`). This will result again in a new coordinate transformation into local coordinates (but these have nothing to do with the local coordinates that you set in the beginning!).
Run the script and select the second *processed* folder (the one containing the data in UTM coordinates).

![20](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/20_binning.png)

This results in a new folder named *3D_Grid_R1*. The "1" in the name stands for just one rectangle. If the area is larger, it might be separated into several rectangles and one folder for each rectangle will be created.

![21](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/21_binningFolder.png)

### Step 10

Open the script [Scripts_for_3D/make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_timeslicesm). Give the number of rectangles that you want to use (`rectangles=1` here) and the other parameters as in the figure below. As a rule of thumb, the `dx_tsl=0.05` should be half of the grid spacing that you gave in [Scripts_for_3D/Radargrams2bins.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#radargrams2binsm). As the profile spacing in this example is relatively large, you should set `nn_radius=2`. Run the script and select the second *processed*-folder (= the folder containing the *3D_Grid_R?*-folder).

![22](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/22_make_Timeslices.png)

A GUI will appear showing the timeslices in the rotated local coordinate system. You can select a different color scale and use the slider to go through the different timeslices.

![23](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/23_tsl.png)

When you activate *Display area in world coordinates (e.g. UTM)* the area will be rotated back and displayed in UTM coordinates.

![24](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/24_tsl2.png)

Close the GUI. The timeslices will be saved not-interpolated in the folder *Timeslices* and interpolated in the folder *interpolated* inside the *Timeslices*-folder.

## Velocity analysis

### Step 11

Open the script [Velocity/Velocity_2D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Velocity-analysis#velocity_2dm) and run it. Select the second *processed*-folder. A GUI will appear in which you can change the color scale, deactivate the gain (because we applied already one during processing), adjust the aspect ratio and show different profiles.

> Note: If you are using Windows and do not see a radargram, try to use your keyboard's arrow keys (left/right) to move the panel to the middle of the screen.

![25](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/25_Velocity.png)

When you click on *Make new v-pick* you can select the apex of one hyperbola and a red hyperobla will be plotted in the radargram with the default velocity of 10 cm/ns. You can now adjust the velocity with the slider until the red hyperbola matches the radargram. When you are happy, press *Save current velocity*. This will save the velocity at this point in a *txt*-file and the hyperbola will be plotted in yellow. You can add futher hyperbola again by pressing *Make new v-pick*. All velocities will be saved in a single file called *Velocity_picks.txt*.

![26](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/26_velocity.png)

## Exporting data for a GIS

### Step 12

We will now export the radargrams as georeferenced *png*-files (= radargram image as *png*-file and corresponding *pgw*-file for the coordinates) using the script [Visualization/saveFigures.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#savefiguresm). This will export the radargrams as "normal" *png/eps*-files with axes and if `save_georef=1` also as georeferenced *png*. If you have the Mapping toolbox installed, you can also export a *shape*-file with the locations of the profiles when `save_shape=1`. Run the script and select the second *processed*-folder.

![27](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/27_savefigures.png)

Now you have a new *Figures* folder containing the "normal" images and a *georef* folder with the georeferenced *png*. The *Figures* folder there is also the *shape*-file with the profile locations. You can import the radargrams by dragging the *png* into a GIS.

![28](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/28_figures.png)

The red lines of the *shape*-file indicate the location of profiles. The radargrams are plotted with t=0ns along their location.

![29](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/29_GIS.png)

### Step 13

You can also save the timeslices as georeferenced *png* with [Visualization/Save_Tsl_Figures.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#save_tsl_figuresm). Sometimes you will have interpolation artifacts around the borders of the area, which you can remove in this step with `removeBorder=1`. Run the script and give the *interpolated* folder inside the *Timeslices* folder.

![30](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/30_Tslfigures.png)

You will get a new folder *georef* inside the *interpolated* folder containing the *png/pgw*-files of the timeslices.

![31](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/31_Tslfolder.png)

Again, you can import them by dragging into a GIS.

![32](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/32_GIS2.png)

## Visualization

## Step 14

You can also visualize the radargrams and timeslices together in MATLAB. Open [Visualization/Tsl_Radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#tsl_radargramsm) and set `timedepth=1` (indicating that the data is in time domain). Run the script and select for "radargrams" the second *processed* folder and for "Timeslices" the interpolated timeslices. A GUI will appear showing the timeslices and radargrams. Activate *Apply coord. transf. to radargrams* and select the *3D_Grid_R1*-folder when asked for a coordinate transformation file (this is related to the rotation of the area during binnng). Then, when you move the mouse inside the radargram a cross will appear at the same position in the timeslices for comparison.

![33](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/33_TslRadargrams.png)
