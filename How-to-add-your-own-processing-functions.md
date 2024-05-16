The following parts are tutorials for experienced users who want to add their own processing functions into [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm), [Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#process_singleprofilem) or [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm). If you want to include them permanently, please create a feature request issue.

## Own functions in [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm)
Step 1: Prepare a function for processing in the same structure as the other processing functions (either for one channel (e.g. *DCremoval*) or using all channels at the same time (e.g. *channelshift*)) and save it in the *Processing* folder.

Step 2: Open [Mala3D.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Multichannel-Processing#mala3dm). Change in the following sections:

```
%% Reading settings from file

if ~exist(fullfile(foldername,settings),'file')...
```
Here in the first part the default *settings.txt* will be prepared. Add here a line for your function (Caution: do_channelshift has to be the last entry! So please add your function somewhere in between.).

Example:
```
fprintf(fid,'do_spectralWhitening 0\nfmin[MHz] 100\nfmax[MHz] 600\nwbands[MHz] 50\n\n');
```

> Check that there are 2 \n in the end of the line. Each parameter has one line. The parameters (e.g. fmin[MHz]) need to be one word with no spacing between parameter name and unit. Give a default value for each parameter.

``` 
else
 

(Part 1:) % get order of processing steps:
```

Add your function to the variable steps. It does not matter where you put it.

```
(Part 2:) % get settings for parameters:
```

Add elseif-structure for your parameters. It does not matter where you put it. 
> Take care that you use new names for your parameters that have not been used by other functions.

```
(Part 3:) for i=1:length(order(order>0))...
```

Add elseif-structure for your function. It does not matter where you put it.
 
```
%%% subfunctions:

function [datatraces,ns,t]=processing(steps,order,datatraces,info,t,params,fh,b)
```

Add a section for your function. The radar data is in variable datatraces with all channels. The corresponding channel number can be found in variable *info(3,:)*. The processed data should be contained in the same order in variable *datatraces* again.


## Own functions in [Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#process_singleprofilem)
Step 1: Prepare a function for processing in the same structure as the other processing functions (either for one channel (e.g. DCremoval) or using all channels at the same time (e.g. channelshift)) and save it in the processing folder.

Step 2: [Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#process_singleprofilem): Here you do not need to change anything! Open *Visualization/processingTestGUI.m* instead: Here you have to make some changes:

```
%% UI controls: -> Processing steps:
```

Here you have to add the buttons for your new functions. For better overview the functions are listed as columns in the GUI. You can add your function e.g. in the 6th column of the GUI (if your monitor is large enough). Use a checkbox for the activation of the function and edit boxes with text labels for the parameters. The width of each column is 200. Run [Process_SingleProfile.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#process_singleprofilem) to check if the layout is correct.
> Take care that you use new names for your parameters that have not been used by other functions. 

```
%%% Callback functions	:

function [] = save_call(varargin)
```

Here the default file *settings.txt* is created. Thus, you have to add your function somewhere here (but not in the end, because channelshift needs to be the last function!). Check that there are 2 \n in the end of the line. Each parameter has one line. The parameters (e.g. *fmin[MHz]*) need to be one word with no spacing between parameter name and unit.

```
%% Processing steps calls
```

Add here a main callback function for your new processing function’s checkbox. It does not matter where you put it. Here you have to use the correct string for the *S.proclist* and you have to activate/deactivate the edit boxes.

```
%% Apply processing steps, function [] = apply_call(varargin)
```

Here you have to add your function’s parameters to the variable *params*. It does not matter where you place it.
> Take care that you use new names for your parameters that have not been used by other functions. 
 
```
%% delete list of processing steps 

function [] = del_call(varargin)
```

Here you have to set the function’s checkbox to *0* and deactivate the edit boxes for the
parameters.

```
%% subfunction:

function [datatraces,ns,tproc,zmig]=processing(steps,order,datatraces,info,x,z,t,params)
```

Here you have to add your function. It does not matter where you place it.



## Own functions in [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm)
Step 1: Prepare a function for processing in the same structure as the other processing functions (either for one channel (e.g. DCremoval) or using all channels at the same time (e.g. channelshift)) and save it in the *Processing* folder.

Step 2: Open the script [Processing.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_2D#processingm) and change following things:

```
%-----------------

disp('Reading processing settings:')

if ~exist(fullfile(pfad_rad,settings),'file')
```

Here the default *settings.txt* file is written. Include your function here (do_applygain has to be the last!). 
> Take care that you use new names for your parameters that have not been used by other functions.

```
% get order of processing steps:
```

Add your function to the variable *steps*. It does not matter where you put it.

```
% get settings for parameters:
```

Add your parameters here. 
> Take care that you use new names for your parameters that have not been used by other functions.

```
% display order of steps

for i=1:length(order(order>0)) ...
```

If your function needs parameters, add your function here. It does not matter where you place it. If it does not have any input parameters, you can skip this step.

```
for k=1:length(order(order>0)) % for all processing steps in right order
```

Add your function call here. It does not matter where you place it.
