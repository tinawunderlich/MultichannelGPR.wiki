The processed data can be imported into a GIS in two forms: Timeslices and radargrams. Additionally you can also export velocity models similar to radargrams.

Georeferenced PNGs of the timeslices can be exported with [make_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Scripts_for_3D#make_timeslicesm) and [plot_Timeslices.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#plot_timeslicesm) as well as [Save_Tsl_Figures.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#save_tsl_figuresm). They consist of a *.png* and a *.pgw*-file. In the GUI of plot/make_Timeslices.m make sure to check *Display area in world coordinates* in order to use the “correct” coordinates, e.g. UTM, and not the local coordinates if the area has been rotated.

Georeferenced PNGs of the radargrams can be exported with [saveFigures.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#savefiguresm). Importing them into GIS will result in a radargram in map view where t0 aligns with the actual coordinates of the profile. The time/depth axis is aligned perpendicular to this line (see figure below). Similarly you can use [saveFigures_vgrid.m](https://github.com/tinawunderlich/MultichannelGPR/wiki/Visualization#savefigures_vgridm) for the export of georeferenced velocity models.

![gis](https://github.com/tinawunderlich/MultichannelGPR/blob/main/img/Radragrams_QGIS.png)

_Radargram in QGIS. The profile is located between the red points, which aligns with t0._
