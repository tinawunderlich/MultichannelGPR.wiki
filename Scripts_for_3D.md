## Mala3D.m

text

## Bins2radargrams.m

This script is used to create radargrams along bins from 3D binned data from *3D_Grid_R?* folders in one data file *radargrams.mat*. If *proc=1*, processed data from */3D_Grid_R?/processed*-folder is used.

Required files are *t.mat*, *x.mat*, *y.mat* and *data.mat* from *3D_Grid_R?* folders (with ? being the numbers of rectangles given at rectangles) or *processed* folders.

1. x, y and t files are read in. A grid of the whole area is produced.

2. Data is read in.

3. Profiles of each x-coordinate (along y, in north south direction) are created.

4. Profiles of each y-coordinate (along x, in west east direction) are created.

Created files are:
- *x.mat*: Local coordinates along the profiles are saved in cells.
- *globalcoords.mat*: Coordinates of the start and end of each profile are stored in cells. If the area has been rotated in [Mala3D.m](Scripts_for_3D/Mala3D) the coordinates are local/rotated
coordinates.
- *radargrams.mat*: Data of the radargrams are stored in cells.
- *t.mat*: corresponding time vector [ns]

Files are saved in folder *Radargrams_bins*. If processed data has been used for creating radargrams the data is saved in folder *Radargrams_bins_proc*.