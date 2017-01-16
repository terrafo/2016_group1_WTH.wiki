Describe the rationale behind the choice of data for the given scenario.

Describe in specific terms the data component of the SDSS:

* type of data used
* data (structure) requirements
* input/output format
* functions created for data handling
* other packages and functions used for data handling (if any)

***


##Sources and type of data
The data necessary for this SDSS can be split into 2 types: static and dynamic. The first one can be also called geographic data, because there are no 

Most of the dynamic data will be simulated, based on the needs that are described in the section about the UML scheme. The reason for this is that the emergency services in the Netherlands do not have protocols involving volunteers and overlaying their response matrix with the framework was beyond the scope of the course(e.g. [Red Cross](http://www.ifrc.org/PageFiles/91936/1207900_Volunteering-in-emergency.pdf)). Due to this, the 'provided'event information is only tailored to the needs of the current plugin functionality. Consequently, events added by the user are also given in the same form.

This lead to a conclusion, that we mainly focus on the functionality of the SDSS rather than the accuracy and realism of the situation. However, when it comes to the static data, the reality must be there to ensure the basic functionality: the base road network that is used to calculate the user path was provided as the course material, while the visual representation is retrieved from the Open Street Map (OSM) and then modified to look like GoogleMaps. This is all done by .qml files which will be further discussed in the section "Visual Component".

##Input/output format
Most of the input data provided with this plugin is given in the form of ESRI shapefiles. The generated data are stored in files named "user" and "Tasks" (both of point type), which both are connected to lists that define tools and skills. They define whether the user will be able to see the events on his screens and join them. The base road network is also given in the Shapefile format, however the geometry is exploded. To simplify the snapping functions, all of the polylines had to be separated into single line segments. As mentioned, not all of the input was in .shp format: to increase loading speeds we decided to generate raster base-maps from the shapefiles made from the OSM data.  

![UML Diagram](https://s29.postimg.org/nsetsuxh3/UML.png)
