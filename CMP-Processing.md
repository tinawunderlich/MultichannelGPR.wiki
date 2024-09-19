For Common midpoint (CMP) data processing you can use the script CMP_Processing.m. For velocity determination you have two options: Manually fitting hyperbolas to the data or semblance calculation.

After pressing RUN, a GUI will open:

![gis](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/CMPStart_mitBuchstaben.png)

_GUI of CMP_Processing.m. The blue letters are for explanation purposes only._

a) First, you need to load your data in the MultichannelGPR format (i.e. *radargrams.mat, global_coords.mat, t.mat, x.mat*). 

b) All profiles will be shown in this list and can be selected here.

c) For correct velocities, make sure that your starting offset between Tx-Rx and the offset-step are set correctly.

d) In this area you will find some more information on the next steps or information.

e) You have two plotting options: wiggle plot or grayscale. The parameter *Scale* controls the amplitude gain of both options. You can also change the aspect ratio of the data plot in g).

![gis](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/CMP_DifferentScales.png)

_GUI of CMP_Processing.m with wiggle plot (left) and grayscale image (right)._

f) You sometimes have a timeshift before t0 and you never start at zero offset. In order to correct the timeshift, press this button and you can interactively pick two points along the ground wave. The program will fit a linear function to this and correct the time axis so that this functions runs through (0,0). This needs to be done for each profile individually.

![gis](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/CMP_timeshift.png)

_Picking of the ground wave (left) and corrected image (right)._

g) In this axis the data will be shown as wiggle plot or grayscale image.

h) For fitting a hyperbola to your data you can press this button. You can then pick an apex point. In plot g) a red hyperbola will be shown with the t0 time and velocity determined by the sliders in i). You will also see the current t0 and v in the information area d).

![gis](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Hyperbola_Fit.png)

_Fitted hyperbola._

i) For adjusting the hyperbola you can use the two sliders for t0 and v. If one slider is active, you can also move it with your keyboard arrow keys (left/right).

j) If you are happy with your hyperbola, you can save the resulting t0 and v in a file called *CMP_data.txt* in the same folder as your data. All results from other hyperbola/other profiles will be saved in the same file.

k) Another option for velocity determination is the semblance calculation. You can press this button for calculation semblance over the specified velocity range given in l). This will take some seconds, please be patient.

![gis](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/GrayScale_Semblance.png)

_Semblance for profile 1._

l) These fields define the velocity range in which the semblance is calculated.

m) In this axis the semblance will be shown.

n) You can automatically pick the maxima in the semblance function. For this you have to define/refine the parameters in o).

o) For automatically pick the maxima in the semblance function adjust the parameters *threshold* (only maxima above this value will be considered), and for clustering the maximum values a DBSCAN algorithm is used with the parameters *eps* (spacing to next neighbors) and *minpts* (minimum number of points for cluster). The results will be displayed in plot m). You can change these parameters in order to refine the result.

![gis](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/AutoPick_Semblance.png)

_Semblance with automatically picked maxima._

p) Another option is to manually pick the maxima. Use this button to activate the picking.

![gis](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/ManualPick_Semblance.png)

_Semblance with manually picked maxima (started)._

q) If you are happy with the selected maxima, you can save the velocities and t0 in the same file. A *Method*-flag in the file indicated how the velocities were determined.

![gis](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/CMP_data_txt.png)

_Resulting txt-file with the velocities for profile 1._
