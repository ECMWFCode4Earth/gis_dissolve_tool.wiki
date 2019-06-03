The aim of this procedure is that for each 5km grid point in the hydrological model we want to know: 1) which river basin it falls within, and then 2) what partner regions regions lie within this basin. The 5km grid point has an attribute called 'MOUids_all' (MOU = Memorandum of Understanding) which records a list all the partner institute IDs which lie within the same river basin as the 5km grid point.

The partner regions come from a different shapefile which stores the separate polygon areas for each individual partner institute, rather than the dissolved partner regions that we have been working with previously.

The location of the 5km grid points is given in a separate shapefile

The river basins are given in the mainbasins shapefile that has been already uploaded to the repository.

The workflow is as follows:
1) Loop through each of the 5km grid points
2) For each point intersect it with the main river basins shapefile. Identify which river basin it intersects and select this one
3) Using the selected river basin, intersect it with the individual (un-dissolved) partner regions shapefile. Identify those partner regions which lie within the river basin. 
4) Extract the partner ID for each of these partner regions which intersect the river basin and assign them to the 'MOUids_all' attribute of the 5km grid point

![](https://github.com/esowc/gis_dissolve_tool/blob/master/riverBasin_lookup_schematic.png)