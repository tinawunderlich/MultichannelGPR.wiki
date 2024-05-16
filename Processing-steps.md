A description of every script contained in the processing folder is presented here in alphabetical order. Each script requires single data traces or data stored in matrices. Information on the required input is found at the beginning of each script. But normally the scripts such as [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm), [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm) or [Spidar_Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#spidar_processingm) handle the input for you.

This documentation only focuses on the effects. For the mathematical expressions please consult the code. The figures below show data on which other processing steps could have been applied previously.

## applygain.m
This script applies a gain curve to the data. The gain parameters in dB can be assigned to five equally long intervals (width depends on length of the trace) by the user. Gain parameters used in the figure below are *[-20, 5, 15, 25, 35] dB*, which are equally distributed over 100 ns time range.

![gain](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Applygain.png)

_Top: Before application of gain, bottom: After application of gain_

## attenuationcorrection.m
Electromagnetic impulses are attenuated as they pass through a geological medium due to absorption. This processing step corrects the attenuation effect by multiplying the trace with a factor $e^{\alpha z}$ with

$\alpha = 0.5 * \sigma * \sqrt{\frac{\mu_0}{\epsilon_0*\epsilon_r}}$

$v = \sqrt{\epsilon_0*\epsilon_r*\mu_0}$

$z = 0.5 * t * v$

with velocity (v in m/s), attenuation coefficient ($\alpha$ in 1/m) , depth (z in m), time (t in s), $\epsilon_0 = 8.854 * 10^{-12} \frac{As}{Vm}$ and $\mu_0 = 4 * \pi * 10^{-7} \frac{H}{m}$.
The relative dielectric permittvity $\epsilon_r$ [no unit] (*eps*) and the electrical conductivity $\sigma$ [S/m] (*sigma*) have to be given by the user.

## bandpass_gpr.m
This processing step filters out frequencies lower and higher than the frequencies that have been given by the user. The variables of the limits are *fstart* for the lowest frequency and *fend* for the highest frequency that will be kept. The unit is MHz. The figure below shows how the slopes of the filter are determined. 

![bandpass](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Bandpass.png)

The figure below shows the effect on a radargram on which a bandpass of 50-400 MHz has been applied (frequency of the antenna was 200 MHz).

![bandpass2](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Bandpass2.png)

_a) before bandpass, b) after bandpass_

## channelshift.m
This processing step is one of the methods that can be used for t0-time correction, especially for multi-channel data. This script shifts the channels of a profile either by *shiftsamples* determined before or tests different shifts of up to a maximum sample number given at *maxshift* to determine the best correlation coefficient with the reference channel which is always channel 1 (mean traces of each channel will be used for the calculation of the correlation corefficient). It can be chosen whether the same *shiftsamples* will be used for all profiles (*OneOrAll=1*) or if the shift and the correlation will be tested for each profile individually (*OneOrAll=2*). The figure below shows the variation of the *shiftsamples* of a campaign. 

![shiftsamples](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Channelshift.png)

_Variation of shifts of each profile for the best coherence with channel 1_

Additionally a cross profile shift can be applied to correct possible offsets of channel 1 between the profiles. The figure below shows the effect on Channel 1 of the profiles after the application of cross profile shift and the normal channelshift. For some data using the same channel shift will work nearly as fine as testing each profile and will save much time in the processing. 

![channelshift](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Channelshift2.png)

_a) Channel 1 of each profile before application of crosschannelshift; b) After application of crosschannelshift c) shiftsamples for Channelshift of channel 1 between profiles_

The next figure shows the effect of the channelshift on the recorded data of the channels of one profile. Used *shiftsamples* in this case were 0, -6 -16, 10, 2, -3, -2, 1.


![channelshift2](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Channelshift3.png)

_Radargrams of all channels of one profile. Top: before channelshift, bottom: after channelshift_


## coherence.m
Coherence describes if neighbouring traces are highly equal with respect to amplitude, phase shift and frequency content. For each sample of a GPR trace in a 3D binned data block, first the correlation coefficient (*cc*) between this trace and each of the surrounding 4 traces is calculated for a defined time window (e.g. half a wavelength or one wavelength). In a second step the coherence (*C*) is calculated as *C=1-cc*. Therefore the coherence has values in the interval [0 2]. *C=0* means that the traces are very similar, *C=2* means high deviation. The resulting 3D block of coherence can be used as input for the creation of timeslices (Code based on the paper by [Trinks & Hinterleitner, 2020](https://www.mdpi.com/2072-4292/12/10/1583)).

## constTraceDist.m
This processing step can be used to make a constant trace spacing. This is especially useful for GSSI data acquired with hand marker or GPS, which results in variable trace spacing of the raw data. The amplitudes for each sample are linearly interpolated onto a constant trace spacing of *dist*, where *dist* has to be given by the user. This step is especially important before migration.

## cutTWT.m
This processing step shortens the length of the time vector, data and time-axis of plots of radargrams to a certain time, which is set by *tmax [ns]*. This is useful if the lower part of a radargram is useless for interpretation because the recording period was too long or the penetration depth was much lower as expected. Furthermore, using a bandpass might result in artifacts at the end of the traces of the recording period which leads to a distortion of the colour scale after applying spherical divergence correction and/or a gain function (will be corrected in a future version). Therefore, cutting the length of the traces should be considered. 

## DCremoval.m
This processing step removes the amplitude offset of each trace individually. A mean of the trace will be calculated and subtracted. Thereby the trace will be shifted to vary around zero amplitude.

## envelope.m
This script calculates the envelope of each trace in the 3D data cube.

## exchange_x_y.m
If you have a left-handed coordinate system in your local coordinates, you can use this function to exchange x and y and thus make a right-handed coordinate system (Figure below). This is required for a Helmert coordinate transformation from local to global coordinates.

![exchangexy](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/coordsystem.png)

## idw3dblock.m
This script applies an inverse distance weighting interpolation in 2D for each sample slice in a 3D binned block.

## idw3dblock_topo.m
This script applies an inverse distance weighting interpolation in 2D for each sample slice in a 3D binned block with topography (because then each sample slice has different samples with values and NaN).

## interpolation.m
Gaps in the radargrams might occur because of missing traces due to technical malfunctions or by calculating a too narrow constant trace spacing. Applying this processing step will close gaps of a given width (*gap*) by interpolation using the mean of the neighbouring traces.

## k_highpass.m
This processing step applies a wave number high pass, which filters out wave numbers below a given value. Horizontal reflections and noise generated by the measurement system can be suppressed. How the slope of the filter is determined is shown in the figure below. 

![khighpass](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/khighpass.png)

![khighpass2](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/khighpass2.png)

_This figure shows the effect on a radargram using kmax = 0.02 1/m (Top: before, Bottom: After filtering)._

## linearInterpolation_3Dcube.m
This script uses all data pixels for each sample slice of the 3D cube to interpolate the gaps in between linearly with a scattered interpolant function. The radius of missing data pixels that shall be interpolated can be given.

## makeAmpspec.m
This script calculates the amplitude spectrum of the traces and the corresponding frequency vector and can be used in [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm).

## normalize2D.m
A variable coupling between the antenna and the ground and differences in the energy emitted by the transmitters can lead to vertical stripes along the profiles. Applying a normalization will reduce this effect because the amplitude of the traces will be adjusted. Every trace will be normalized separately by dividing the trace by the *qclip*-quantile of absolute amplitudes (e.g. if *qclip=0.98* (default value), 98 % of the amplitudes in the normalized traces will be below 1). 

## normalize3D.m
This script normalizes all traces of a 3D block as described for 2D above.

## reduceNumberOfSamples.m
When you recorded the data with a high number of samples and want to reduce the file size, you can reduce the number of samples by just taking each n-th sample.

## removeHorizontalLines.m
The ground and air wave are seen as horizontal lines at the surface and some background noise may also cause horizontal lines at larger times. By subtracting a mean or median trace these effects can be removed. If *meanmedian=1* or *meanmedian=’mean’* the mean trace will be subtracted. Otherwise the median trace will be subtracted. *numtraces* specifies the number of traces for a moving window over which the mean or the median is calculated. If *numtraces=0* all traces of a profile are used. 

## semblanceSmoothing.m
This processing step will compare the value of a datapoint in a 3D grid to its surrounding datapoints in order to smooth the data (based on [Wilken at al. 2019](https://onlinelibrary.wiley.com/doi/10.1002/arp.1735)). The user can choose between a double cone (*sembflag=1*) or a rotating slice (*sembflag=2*) with the datapoint for comparison in the centre (see figure below). The rotating slices or cones are moved through the whole 3D data cube with every point in the center and the semblance is calculated as

$S(x_i, y_i, t_i, d_k) = \frac{(\sum{Amplitudes on cone})^2}{\sum{(Amplitudes on cone)^2}}$

with $S(x_i, y_i, t_i, d_k)$ being the semblance for gridpoint $(x_i, y_i, t_i)$ and dip $d_k$.

For every point the maximum semblance for all different slices and cones centered around this point will be calculated and for the settings with maximum semblance the mean of all points on the cone or slice will be calculated resulting in smoothing of the data cube. Then this smoothed data cube is multiplied with a coherence filter *C=SmaxL* using the maximum semblance cube *Smax* and the exponent *L=sembexp*. If *L* is larger, more incoherent noise will be suppressed.

![semblance](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Semblance.png)

_Semblance smoothing operator for sembflag=2 (left, rotating slice) and sembflag=1 (right, double cone). The center point is marked in red with red line around which the slice is rotated in steps of 10° (for sembflag=2). Due to the regular grid points (sample points) in the 3D cube, the slice and cone will be approximated by points on this grid (c: yellow points for cyan slice, green points for blue slice)._

## spectralWhitening.m
In order to adjust the signal between different channels of the system and to filter out noise spectral whitening can be applied. [Lee (1986)](https://pubs.usgs.gov/of/1986/0108/report.pdf) proposed spectral whitening in the frequency domain as $\tilde{S}(\omega) = S(\omega) * A^{\alpha - 1}(\omega)$, where $\tilde{S}(\omega)$ is the output of the spectral whitening in the frequency domain, $S(\omega)$ is the original trace in frequency domain, $A(\omega)$ is the amplitude spectrum of the autocorrelation of the original trace and $\alpha$ controls the amount of spectral whitening. In order to stabilize the process the script uses a mean amplitude spectrum of the autocorrelation of all input traces as filter. This is done for every channel individually. After inverse Fourier transform the traces are divided by the squareroot of alpha in order to get approximately the same amplitude level as before.
> Note: Please use this function with caution, I’m still not satisfied with the result.

## sphericalDivergence.m
Due to geometrical spreading the signal will lose energy as it travels through the ground. This processing step will correct this effect by multiplying each sample of the traces with the corresponding time value.


## t0corr_tresh.m
This is a possible method for t0 correction. The user sets a certain value for an amplitude threshold and every trace will be cut when this value is reached the first time. If normalization is applied before this t0 correction the value has to be adjusted. To determine the value using [Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#process_singleprofilem) beforehand is beneficial.

## t0correction.m
For this correction the t0 time value has to be determined on a reference trace, which is also selectable during [Check_t0.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#check_t0m). A cross-correlation between every trace and the reference trace will be calculated individually. The best correlation will be chosen to shift the trace and cut at t0.


## t0shift.m
This method just cuts all traces before t0, which has to be given by the user. This method is for example useful when reducing the pre-recorded part of the trace from GSSI data. I recommend this method for single-channel data with stable t0.

## traceinterpolation.m
The mean of absolute amplitudes of every trace will be calculated as well as the mean of the absolute amplitude of all traces. If the mean of a trace will be more than *maxfactor* times the mean of all traces or less than *1/minfactor* times the mean of all traces it is considered as a bad trace. If there is only one bad trace it will be replaced by the mean of the two neighbouring traces. If there are more than one bad trace next to each other the traces will be replaced by linear interpolation of the good traces bordering. Bad traces at the edge of a radargram will be substituted with the good trace next to it. *minfactor* and *maxfactor* have to be given by the user. The figure below shows the effect on a radargram using *minfactor=maxfactor=2*.
> Note: For interpolation missing traces (NaN values), use [interpolation.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Processing-steps#interpolationm) instead.

![traceinterpolation](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Traceinterpolation.png)

_a) The radargram before TraceInterpolation shows some strange traces; b) After TraceInterpolation;
c) Traces with a mean of absolute amplitudes above or below a certain threshold defined by minfactor and maxfactor are replaced._


## turnProfiles.m
If profiles have been collected in zigzag-mode, it is nicer for visualization to have them all running in the same direction. This is achieved by using this script in [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm).

