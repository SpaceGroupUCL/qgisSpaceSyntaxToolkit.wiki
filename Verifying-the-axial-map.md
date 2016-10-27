## Problems in axial maps
The verification of the axial map checks for possible geometry and topology problems with the model. These may include:

a) __Small lines__ – lines with a length below the minimum threshold (default: > 1 m)

b) __Coinciding points__ – lines with both end points coinciding

c) __Polylines__ – lines made up of more than one segment

<img src="https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/blob/master/documents/images/figure%207a_sst_map_error_polyline_sel.png" "polylines" width="150">

d) __Duplicate geometry__ – two lines with identical geometry

<img src="https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/blob/master/documents/images/figure%207b_sst_map_error_duplicate_sel.png" "duplicates" width="150">

e) __Short lines__ (undershoots) – lines whose endpoints are close than the minimum threshold to another line without intersecting (default: > 1 m)

<img src="https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/blob/master/documents/images/figure%207c_sst_map_error_short_sel.png" "undershoots" width="150">

f) __Orphans__ – lines that are not intersecting any other lines

<img src="https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/blob/master/documents/images/figure%207d_sst_map_error_orphan_sel.png" "orphans" width="150">

g) __Unlinked orphans__ - orphans that result from the presence of an unlink

<img src="https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/blob/master/documents/images/figure%207e_sst_map_error_orphan_topo_sel.png" "unlinked orphans" width="150">

h) __Islands__ – groups of intersecting lines that are disconnected from the main map

<img src="https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/blob/master/documents/images/figure%207f_sst_map_error_island_sel.png" "islands" width="150">

## Verification process
Clicking the “Verify” button in the “Verify layer” tab starts the verification of the selected layer, and when the process concludes, any problems found will be listed in a report. The problems listed in the report can be filtered by type of problem in the “All problems” drop-down menu. The number in brackets indicates the total number of occurrences of a problem.

<img src="https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/blob/master/documents/images/figure%208a_rsst_map_verification_11_problems.png" "full report" width="300">
<img src="https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/blob/master/documents/images/figure%208b_sst_map_verification_problem_island.png" "filtered list" width="300">

When verifying the axial map, if an unlinks layer is selected, the unlinks are taken into account and can reveal topological problems due to unlink disconnections. This unlinks layer must also be verified and fixed for the axial map verification results to be completely correct. (See [Verifying the unlinks](https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/wiki/Verifying-the-unlinks)).

The “Settings” button gives access to the distance thresholds used in the verification process (Fig. 9). The “Axial crossing threshold” value is used to identify short lines (default = 1m). The “Minimum axial length” value is used to identify small lines (default = 1m). These values can be changed to increase or reduce the verification tolerance to suit the level of accuracy of the model.

![verification parameters](https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/blob/master/documents/images/figure%209_sst_verification_defaults.png)

## Inspecting and correcting problems
Selecting an entry in the problems report automatically selects and zooms into the corresponding line or group of lines. Once located, the user can use the editing mode and modify or remove the line(s) (Fig. 10). The lines are identified by their unique ID, which is the primary key of a geodatabase layer, an existing layer attribute called “ref”, “id”, “pk”, “pkid”, “sid”, “uid” or “fid”, or the internal QGIS feature id when none of the previous is available or valid.

![verification parameters](https://github.com/SpaceGroupUCL/qgisSpaceSyntaxToolkit/blob/master/documents/images/figure%2010_sst_map_fix_island.png)

__Notes__:
The verification process is faster if the data is in a geodatabase because it makes use of optimised SQL queries. This can be important when working with very large maps.
The verification process is meant for axial maps only. It does not identify any possible problems in segment maps or road centre line maps, for example
