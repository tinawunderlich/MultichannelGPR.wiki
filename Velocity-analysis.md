## Velocity_2D.m

This script for determining propagation velocities from diffraction hyperbola in zero-offset data.

In this script you have two possibilities to choose radargrams:
* You can give the *rSlicer*-folder and the program automatically determines the number of available profiles from folder *rSlicerfolder/profiles2mat/proc*.

* You can give the location of any folder containing *radargrams.mat, x.mat, global_coords.mat* and *t.mat*. If a file *radargrams.txt* is present (if created by [profiles2radargrams.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#profiles2radargramsm)), it will be read and profile numbers and channels will be listed correctly. If this file is not present, the radargrams will be numbered automatically and the channel is set constantly to 1.

The GUI below will be displayed. On the left hand side you can select the displayed profile and channel and make some basic settings about aspect ratio, gain and colorscale.

![v](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/VelocityPicking.png)

You can add a hyperbola by clicking on *Make new v-pick* and selecting the apex in the radargram. You can use the slider to adjust the velocity and optionally use the text field for changing the length of the hyperbola. If you are satisfied with the visual correlation you can click on *Save current velocity*, which saves the location and velocity of this hyperbola in a file (*Velocity_picks.txt*) and changes the color of the hyperbola to yellow. If this file already exists, the new velocity will be appended.
> If the *Auto v (via semblance)* checkbox is active, the velocity will be determined automatically using the picked apex. Note: Use with caution! Only works well for very clear hyperbolas!


## Make_1Dv.m
You can either write your own script to create a velocity function from the velocity picks or you can use this script as basis, which reads the file *Velocity_picks.txt* and plots the velocity distribution in 3D, 2D and 1D (see figures below). You will also be able to fit the picks with a polynomial or exponential function (v=a*exp(b*t)+c). At the end this fitted function is saved in two mat-files: *vrms.mat* and *tv.mat*, which can be used e.g. for migration.

![v3d](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Velocity3d.png)

![v2d](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/VelocityFlaeche.png)

![v1d](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/mittlereVFunktion.png)
