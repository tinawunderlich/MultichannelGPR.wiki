The 3D blocks of binned data can be exported as *.sgy*-files and imported into [Kingdom Suite](https://www.spglobal.com/commodityinsights/en/ci/products/kingdom-seismic-geological-interpretation-software.html) for visualization and picking. This is done in the following way:

Start Kingdom Suite and select *Surveys* and *Import sgy*. Follow the next figures:

![S1](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/S1.png)

_Import SEGY File(s) into Single 2D or 3D Survey_

![S2](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/S2.png)

_Select the sgy file with “browse...”_

![S3](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/S3.png)

_Choose “amplitudes”_

![S4](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/S4.png)

_Load traces sequentially_

![S5](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/S5.png)

_Give a survey name and give Inline/crossline Min/Max values and bin spacing (all can be found in
*?_Info.txt* in the sgy-folder. Then click on “Load World Coordinates"._

![S6](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/S6.png)

_Click on “Load” to load the file *_CoordinateInfo.dat from the sgy-folder._

![S7](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/S7.png)

_Check if area rotation is correct._

![S8](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/S8.png)

_Import all CDPs_

![S9](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/S9.png)

_Check for correct sample interval and time range. 0.099 s are related to 99 ns range._

![S10](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/S10.png)

_Set output data format to 32 bit._