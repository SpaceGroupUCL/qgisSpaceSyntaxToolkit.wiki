Spatial analysis requires that the two layers are in the same coordinate system (CRS), otherwise the calculations are wrong because the coordinates have completely different values. If the layers have different CRS they can still look in the same place because of the on-the-fly transformation feature in QGIS. If you switch this off, you should see the layers move to different locations.

To check the CRS of individual layers you have to look at the layer properties, not the general QGIS map CRS. If indeed they have different CRS and you want to **transform** one of them to match the other CRS, you have to **choose "Save as..." from the layer menu** or context menu **and select the desired CRS** when saving. This recalculates the coordinates to the new CRS. Then open this new file and your analysis should work.

If layers move to different places when you change CRS, it's because you have set the layer's CRS to a different (wrong) one in the properties window, instead of transforming it as described above.

The best practice for working with CRS is:
* when you start a project find out the correct projected CRS for your location
* transform all data that you have to that CRS
* only work with those data layers from then on
* ensure that any new layer created is in the correct CRS
* if you export a layer to CAD and reimport it to QGIS, make sure that you set the correct CRS in the CRS window when opening it. dxf files does not contain any CRS information and you have to inform QGIS about it.

[Back to the FAQ](https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/wiki/FAQ)