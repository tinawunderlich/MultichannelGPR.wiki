A description of every script contained in the processing folder is presented here in alphabetical order. Each script requires single data traces or data stored in matrices. Information on the required input is found at the beginning of each script. This documentation only focuses on the effects. For the mathematical expressions please consult the code. The figures below show data on which other processing steps could have been applied previously.

## applygain.m
This script applies a gain curve to the data. The gain parameters in dB can be assigned to five equally long intervals (width depends on length of the trace) by the user. Gain parameters used in the figure below are *[-20, 5, 15, 25, 35] dB*, which are equally distributed over 100 ns time range.

![gain](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Applygain.png)

_Top: Before application of gain, bottom: After application of gain_

## attenuationcorrection.m
Electromagnetic impulses are attenuated as they pass through a geological medium due to absorption. This processing step corrects the attenuation effect by multiplying the trace with a factor eαz with

