## LayerPicking.m
This script can be applied on radargrams in the format of *radargrams.mat*, *global_coords.mat*, *x.mat* and *t.mat* (or *z.mat*). The parameter *tzflag* only changes the labelling of the yaxis (if time or depth) and the labelling of the exported *txt*-file, but has no further computational impact. When started, the script produces a GUI for picking of layers (see figure below) and the first profile will be shown in h) and j).

![Layer picking](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/LayerPicking.png)

First, you can set the aspect ratio in c) and change the colour scale in e). 

In part d) you can choose the profile (this is not the original profile number, but the continuous numbering in *radargrams.mat*), which will be displayed in j) and which is the active figure for picking. If in part i) the checkbox *auto* is activated, in part j) the last profile shown in k) will be displayed for comparison. This is helpful for following layers across different profiles. You can also uncheck *auto* or choose a different profile number for comparison manually. It is advisable to go through all profiles before starting to pick and have a look at the continuity of layers.

For picking of a layer you have to give a layer ID and name in part f). You can also choose between lines or points. Then you can click on *Start picking*. A colour dialogue lets you choose the colour of the picks and then you are able to click in the radargram in part k) and when finished press *Enter*. The picks will be displayed in the colour chosen and the line will be labeled with the layer ID. In part a) this layer will be listed. You can pick several lines with the same ID/name combination in the same or other profiles. You can add another layer by changing the layer ID and optionally the name (several layers with different IDs can have the same name) and click on *Start picking*. For every new layer-ID/name you have to choose a new colour. If you want to make a new line for a layer in the layer list (part a)), just click on the layer in the list and then *Start picking*.

You can either delete one line by clicking on it or you can delete all picks in the current profile in part g). If you want to delete all picks in all profiles of one specific layer-ID/name, you can choose the layer in the list (part a)) and click on *Delete current layer* in part b).

You can save all picks in a *.txt*-file by pressing *Save all picks* in part b). This *.txt*-file can also be loaded again with *Load picks*. Thus, it is easy to stop picking and continuing later. If you want to change the colour of a layer, you can change the corresponding RGB values in the *.txt*-file and load it again.

If you have very long profiles they will not be displayed completely, depending on your chosen aspect ratio. The scrollbars of both plots j) and k) are connected as default, but individual scrolling can be enabled by unticking box l).

## Plot_Radargrams_Timeslices_3D.m
If you want to plot selected timeslices and radargrams together in 3D, you can use this script. The resulting figure can be rotated with the mouse.

![plot radargrams tsl](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Tsl_Radargrams_3D.png)

## plot_Timeslices.m
If you want to plot existing timeslices (either raw or interpolated) you can use this script and select either the folder *Timeslices*, *Timeslices_proc*, *Timeslices/interpolated* or *Timeslices_proc/interpolated*. The same GUI as for [make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_timeslicesm) will appear.

## ReadPlotLayerPicks.m
Although the purposes and further processing of the layer picks will be quite differently for each case study, a script is provided as a basis for simple plotting. You can modify this script according to your needs.
The picks are read and organized with corresponding colours. The different layers are then plotted as depth plots, plotted on the radargrams and interpolated in 3D and cut at specific depths/times.

## Save_Tsl_Figures.m
If you have already created timeslices with [make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_timeslicesm), you can use this script for saving of figures without using the GUI in make/plot_Timeslices. There is also the possibility to remove a small border around the area that might suffer from interpolation artifacts. In addition you can apply a 2D median filter to smooth the timeslices.
Timeslices will be saved as georeferenced png that can be directly loaded into a GIS. 

## saveFigures.m
This script saves the radargrams in *radargrams.mat*-format as *.png* or *.eps*-files. It does not provide processing steps, but has some options for colorscale and plot layout. If some picks have been made with [LayerPicking.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#layerpickingm), you can also plot them in the figures. In addition it saves a map where all profiles are indicated by arrows. It is also possible to export the radargrams as georeferenced PNGs, where t0 aligns with the profile coordinates and time/depth is perpendicular to it. These can be directly loaded into a GIS.

## saveFigures_vgrid.m
This script saves the velocity models in *vgrid.mat* used for migration as *.png* or *.eps*-files. It is also possible to export the models as georeferenced PNGs, where t0 aligns with the profile coordinates and time is perpendicular to it. These can be directly loaded into a GIS.

## saveProfileLocations.m
With this script you can export a *shape*-file for direct import into a GIS with the locations of the profiles in *radargrams.mat*.

## Tsl_Radargrams.m
When starting the script you have to choose a folder containing timeslices and a folder containing radargrams in the format *radargrams.mat* (and corresponding *.mat*-files). When the area has been rotated during [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm) or [Radargrams2bins.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#radargrams2binsm) and thus has local coordinates, the two plots will not be connected (see figure below, see also the coordinates at the axes of the timeslice-plot in comparison with the X,Y-coordinates of the radargram). 

![radargramsTsl](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Tsl_Radargrams.png)

Above the radargram the coordinates (ProfileX,T) show the local coordinates of the mouse cursor inside the radargram (corresponding to the displayed axes). The (X,Y)-coordinates show the current global coordinates. In order to connect the two displays you can activate the checkbox *Apply coordinate transformation* to radargrams, which allows you to choose a folder containing the file *coordtrans.mat*. Now the (X,Y)-coordinates of the radargram changed to local coordinates (corresponding to the rotated area) and if you move with the cursor in the radargram you will see a red cross moving in the timeslices at the same position (see figure below).
> Processing is not provided with this script, so use already processed timeslices and radargrams.

![radargramsTsl2](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Tsl_Radargrams2.png)

## View_3Dblock.m
This script requires the folder *3D_Grid_R?*. The 3D blocks are read and displayed as a 3D cube, which can be rotated and sliced (see figure below).
The only processing step provided here is to use a gain function. All other processing steps have to be either done during [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm) or with [Processing_3Dblocks.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#processing_3dblocksm).
> Note: During processing in [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#mala3dm) or [Radargrams2bins.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#radargrams2binsm) no interpolation is applied. Thus, it is advisable to interpolate the 3D block with [Processing_3Dblocks.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#processing_3dblocksm) before using View_3Dblock.m.

The location of the slices in all three directions can be either given by a number (only locations along the bins are allowed) or by moving the sliders. When *3D view* is activated you can rotate the block by the normal Matlab-tool. Otherwise the slices are displayed in 2D.
You can also give a folder name for saving the currently displayed figure. The figure name is created automatically from the location of the sliders and the choice of view.

![view 3d](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/View3D.png)





