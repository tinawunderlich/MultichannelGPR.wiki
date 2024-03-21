## Velocity_2D.m

This script for determining propagation velocities from diffraction hyperbola in zero-offset data.

In this script you have two possibilities to choose radargrams:
* You can give the *rSlicer*-folder and the program automatically determines the number of available profiles from folder *rSlicerfolder/profiles2mat/proc*.

* You can give the location of any folder containing *radargrams.mat, x.mat, global_coords.mat* and *t.mat*. If a file *radargrams.txt* is present (if created by [profiles2radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#profiles2radargramsm)), it will be read and profile numbers and channels will be listed correctly. If this file is not present, the radargrams will be numbered automatically and the channel is set constantly to 1.

The GUI below will be displayed. On the left hand side you can select the displayed profile and channel (b) and make some basic settings about the maximum time range (c), aspect ratio (d), gain (e) and colorscale (f). If the radargram (a) is longer than the screen, you can use the scrollbar. 

> For Windows/Linux users: Probably you will not see the scrollbar below the plot. You can also scroll by moving the mouse inside the panel and press the left/right arrow keys on your keyboard.

![v](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Velocity2d_new.png)

You can add a hyperbola by clicking on *Make new v-pick* (g) and selecting the apex in the radargram. You can use the slider (i) to adjust the velocity and optionally use the edit field (k) for changing the length of the hyperbola. If you are satisfied with the visual correlation you can click on *Save current velocity* (l), which saves the location and velocity of this hyperbola in a file (*Velocity_picks.txt*) and changes the color of the hyperbola to yellow. If this file already exists, the new velocity will be appended. If you are unhappy with your pick (and you did not save it), you can just make a new v-pick (g) and the old (red) hyperbola will disappear. 
> Red hyperbola: active, not saved; yellow hyperbola: saved

If the *auto v* box (h) is activated, you can click on an apex point and the program will automatically determine the velocity as described in [this paper](https://www.mdpi.com/2072-4292/14/15/3665). The following figure illustrates what is done internally: a) A box of size [2*hyperbola length (k), time range (j)] is cut from the radargram. b) A threshold is applied to the box so that only the strongest amplitudes remain. c) The C3 algorithm (column connection clustering, [Dou et al. 2017](https://ieeexplore.ieee.org/document/7572995?section=abstract)) is applied resulting in one cluster (black) and a "central string" (red points). d) The red points are fit by a hyperbola function yielding velocity, t0 and x0 of the apex point, which is given back to the main GUI.

![automatic v determination](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Velocity_auto.png)


## Make_1Dv.m
You can either write your own script to create a velocity function from the velocity picks or you can use this script as basis, which reads the file *Velocity_picks.txt* and plots the velocity distribution in 3D, 2D and 1D (see figures below). You will also be able to fit the picks with a polynomial or exponential function (v=a*exp(b*t)+c). At the end this fitted function is saved in two mat-files: *vrms.mat* and *tv.mat*, which can be used e.g. for migration.

![v3d](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Velocity3d.png)

![v2d](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/VelocityFlaeche.png)

![v1d](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/mittlereVFunktion.png)
